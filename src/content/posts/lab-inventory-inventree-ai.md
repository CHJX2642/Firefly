---
title: 从 0 到 1 搭一套实验室耗材管理系统：InvenTree + Tailscale + AI 入库
published: 2026-11-22
tags:
  - InvenTree
  - 实验室管理
  - Tailscale
  - Docker
  - Python
  - AI
category: 技术教程
description: 用 InvenTree 做私有化库存、Tailscale 组私网、手机扫码，再加一个用自然语言录入到货的 AI 小工具。完整记录架构选型、部署、HTTPS、库存初始化、AI 入库设计、备份恢复和踩过的坑。
pinned: false
comment: true
image: images/lab-inventory-cover.png
---

# 从 0 到 1 搭一套实验室耗材管理系统：InvenTree + Tailscale + AI 入库

> 两个实验室的电阻、电容、连接器、耗材和工具，之前全靠 Excel 和记忆管理。结果就是：同规格的零件重复建档、东西不知道放在哪个柜子、领用没有记录、盘点永远对不上。
>
> 这两天把它做成了一个小系统：**InvenTree 做库存底座，Tailscale 解决远程访问，再写一个 AI 入库工具，让"贴一份到货清单 → 核对 → 写进库存"变成一分钟的事。**
>
> 本文所有 IP、域名、端口、账号均为占位符，请替换成你自己的；文末专门有一节讲隐私和凭据管理。

## 一、需求：Excel 到底哪里不够用

先把问题列清楚，才知道该找什么工具。

| 痛点 | Excel 的表现 |
|------|--------------|
| 同名不同规格 | 「10k 电阻」和「10k 0603 电阻」混在一行 |
| 不知道在哪 | 只有总数量，没有库位 |
| 无法追溯 | 没有批次、没有领用记录 |
| 多人协作 | 文件传来传去，版本混乱 |
| 盘点 | 只能全表重数，没有差异记录 |
| 手机 | 仓库里拿着手机没法方便地查和改 |

所以需求可以归纳成六条：

1. **物料主数据**：一个规格一个档案，阻值、容值、封装、耐压要能区分
2. **批次 + 库位**：同一零件可以分散在多个实验室、多个柜子
3. **条码**：手机扫一下就能定位到零件或库存项
4. **到货录入要快**：这是最高频、最烦的操作
5. **私有部署**：库存数据不放第三方 SaaS
6. **能备份、能恢复**：数据丢了比没有系统更糟

## 二、选型：为什么是 InvenTree

| 方案 | 优点 | 缺点 |
|------|------|------|
| Excel / 在线表格 | 零成本，上手快 | 没有批次、库位、权限、扫码 |
| 自己写 CRUD | 完全贴合需求 | 工作量大，坑都在后期 |
| Snipe-IT | 开源、成熟 | 偏固定资产管理，耗材批次不顺手 |
| **InvenTree** | **零件 / 批次 / 库位 / 条码 / REST API 全都有** | 需要自己部署和运维 |

选 InvenTree 的关键原因是它的数据模型刚好对上实验室的用法：

| 对象 | 含义 | 例子 |
|------|------|------|
| **Part Category** | 物料是什么类别 | 电子元器件 / 电阻 |
| **Part** | 一个可区分规格的零件 | 10 kΩ 0603 电阻 |
| **Stock Location** | 东西放在哪 | 1 号实验室 / A 柜 / 3 号抽屉 |
| **Stock Item** | 某零件在某库位的批次和数量 | 2 号实验室 +100 颗，批号 `AI-...` |

而且它提供了完整的 REST API，这是后来能做 AI 入库的前提。

## 三、整体架构

```mermaid
flowchart TB
    subgraph Win["Windows 电脑"]
        E[Edge 专用窗口]
        L[启动器 .cmd]
        AI1[AI 入库<br/>127.0.0.1:18796]
    end

    subgraph Phone["Android 手机"]
        TS1[Tailscale]
        APP[InvenTree App<br/>扫码]
        AI2[手机浏览器<br/>AI 入库]
    end

    subgraph Srv["云主机 /opt/inventree-lab"]
        subgraph Docker["Docker Compose"]
            CAD[Caddy]
            WEB[InvenTree Web]
            WK[Worker]
            DB[(PostgreSQL)]
            RD[(Redis)]
        end
        AIS[AI 入库服务<br/>Tailscale IP:18796]
    end

    LLM[大模型 API<br/>Chat Completions]

    L -->|SSH -L 隧道| CAD
    E -->|https://域名:56259| CAD
    AI1 -->|SSH 隧道| CAD
    TS1 --> APP
    APP -->|https://域名:56259| CAD
    TS1 --> AI2
    AI2 --> AIS
    AIS --> CAD
    AI1 --> LLM
    AIS --> LLM
    CAD --> WEB
    WEB --> DB
    WEB --> RD
    WK --> DB
```

三条访问路径，各自独立：

| 路径 | 走什么 | 用途 |
|------|--------|------|
| Windows → InvenTree | 本机 SSH 隧道 | 电脑上管理库存 |
| Android → InvenTree | Tailscale 私网 | 手机扫码、查库存 |
| 两端 → AI 入库 | 桌面走 SSH，手机走 Tailscale | 自然语言录入到货 |

**核心原则：库存端口不直接暴露公网。** 电脑走 SSH 端口转发，手机走 Tailscale 私网，服务器上再用防火墙只放行指定来源。

## 四、第一步：部署 InvenTree

### 4.1 环境要求

| 项目 | 建议 |
|------|------|
| 系统 | CentOS Stream 9 / Ubuntu 22.04+ x86_64 |
| 配置 | 2 核 4 GB，100 GB 磁盘（小团队够用） |
| Docker | 24+，Compose **2.24.4+**（旧版本不支持 `!override` 语法） |
| 时区 | `Asia/Shanghai` |

```bash
dnf install -y dnf-plugins-core ca-certificates openssl python3 nftables cronie tar
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker crond
timedatectl set-timezone Asia/Shanghai
docker compose version
```

### 4.2 目录结构和环境变量

部署根目录统一放在 `/opt/inventree-lab`：

```
/opt/inventree-lab/
├── docker-compose.yml      # 官方 Compose
├── compose.tunnel.yml      # 本项目的覆盖文件
├── Caddyfile
├── .env                    # 数据库密码等
├── data/                   # 持久化数据、备份
└── private/                # 证书、令牌、脚本（0700）
```

`.env` 的关键字段：

```ini
COMPOSE_PROJECT_NAME=inventree-lab
COMPOSE_FILE=docker-compose.yml:compose.tunnel.yml
INVENTREE_TAG=1.7.3
INVENTREE_SITE_URL=http://127.0.0.1:18091

INVENTREE_DB_ENGINE=postgresql
INVENTREE_DB_HOST=inventree-db
INVENTREE_DB_NAME=inventree
INVENTREE_DB_USER=inventree
INVENTREE_DB_PASSWORD=<随机生成的强密码>

INVENTREE_CACHE_ENABLED=True
INVENTREE_CACHE_HOST=inventree-cache
INVENTREE_BACKUP_DIR=/home/inventree/data/backup
INVENTREE_BACKUP_KEEP_COUNT=7
```

> 💡 数据库密码用 `openssl rand -hex 32` 生成，不要手写。

### 4.3 只监听回环的覆盖文件

官方 Compose 默认会把端口暴露出去。我们的做法是**只绑本机回环**，外部一律通过 SSH 隧道或 Tailscale 进来：

```yaml
# compose.tunnel.yml
services:
  inventree-proxy:
    environment:
      INVENTREE_SITE_URL: http://
    ports: !override
      - '127.0.0.1:18091:80'
```

### 4.4 初始化和启动

```bash
cd /opt/inventree-lab
docker compose config --quiet
docker compose pull --policy missing

# 建表 + 收集静态文件
docker compose run --rm -T inventree-server invoke migrate static

# 创建初始管理员（密码写到 private/ 下，0600）
openssl rand -hex 24 > private/admin-bootstrap
DJANGO_SUPERUSER_USERNAME=lab-admin \
DJANGO_SUPERUSER_EMAIL=lab-admin@localhost \
DJANGO_SUPERUSER_PASSWORD=$(cat private/admin-bootstrap) \
docker compose run --rm -T \
  -e DJANGO_SUPERUSER_USERNAME -e DJANGO_SUPERUSER_EMAIL -e DJANGO_SUPERUSER_PASSWORD \
  inventree-server python3 src/backend/InvenTree/manage.py createsuperuser --noinput

docker compose up -d --wait --wait-timeout 300
docker compose ps
curl --fail http://127.0.0.1:18091/api/system/health/
```

健康检查返回 `{"status": "ok"}` 就说明五个容器都起来了：

```
五容器：Caddy / InvenTree Web / Worker / PostgreSQL 17 / Redis 7
```

> ⚠️ **第一次登录后立刻改密码**，并把新密码存进密码管理器。初始密码文件用完删掉。

## 五、第二步：初始化分类和库位

InvenTree 装好是空的。与其在网页上一个个点，不如用 API 脚本建好约定的结构。

目标结构：

```
物料分类
├── 电子元器件
│   ├── 电阻
│   ├── 电容
│   ├── 集成电路
│   └── 连接器
├── 通用耗材
├── 工具
└── 仪器

库位
├── 1 号实验室
└── 2 号实验室
```

脚本的核心是**幂等**：已存在的就跳过，重复执行不会建重复档案。

```python
def ensure_item(opener, auth, route, existing, name, parent=None):
    for item in existing:
        if item["name"] == name and item.get("parent") == parent:
            print(f"Present: {name}")
            return item["pk"]
    created = request(opener, auth, route, {
        "name": name, "parent": parent, "description": name
    })
    existing.append(created)
    print(f"Created: {name}")
    return created["pk"]
```

跑完应该看到两个库位和八个分类，每个要么 `Created` 要么 `Present`。

> 💡 这一步要在初始密码还有效时做。如果你已经改了密码，把脚本里的认证改成新密码或改用 API Token。

## 六、第三步：Tailscale 组私网

### 6.1 为什么不用公网端口

最初确实试过直接开公网高端口，结果遇到：TLS 连接重置、超时、运营商网关拦截。而且公网暴露库存系统本身也不是个好主意。

Tailscale 的思路很简单：**把服务器和手机放进同一个虚拟私网（Tailnet）**，彼此用 `100.64.0.0/10` 网段通信，不经过公网入口。

### 6.2 服务器加入私网

```bash
dnf config-manager --add-repo https://pkgs.tailscale.com/stable/centos/9/tailscale.repo
dnf install -y tailscale
systemctl enable --now tailscaled
tailscale up --hostname=inventree-lab
tailscale ip -4
```

记下输出的 `100.x.x.x` 地址，后面 DNS 和防火墙都要用。

### 6.3 手机加入同一私网

Android 安装 Tailscale，用**同一个账号**登录，批准 VPN 请求。回到服务器执行：

```bash
tailscale status
```

能看到手机节点就说明通了。

> ⚠️ Android 同一用户/工作资料同时只能启用一个 VPN。如果手机上还开着别的 VPN，先确认当前生效的是 Tailscale。

### 6.4 域名指向私网地址

在 Cloudflare 加一条 A 记录：

| 字段 | 值 |
|------|-----|
| 类型 | `A` |
| 名称 | `inventory`（对应 `inventory.example.com`） |
| 地址 | 服务器的 **Tailscale IP** |
| 代理状态 | **仅 DNS**（灰云） |
| TTL | Auto |

这样域名只在 Tailnet 内可解析，公网查不到真实地址。

## 七、第四步：给私网域名签 HTTPS 证书

即使走私网，浏览器和 App 仍然需要可信证书，否则会一直弹警告。

用 **Lego + Cloudflare DNS-01** 签发，不需要开放 80/443：

```bash
# 1. 准备 Cloudflare API Token
#    权限：Zone → DNS → Edit，Zone → Zone → Read
#    范围：只限你自己的那个域名

# 2. 下载 lego（校验 SHA-256 后解压）
curl -fLO https://github.com/go-acme/lego/releases/download/v5.6.0/lego_v5.6.0_linux_amd64.tar.gz
sha256sum -c <(echo "<官方校验值>  lego_v5.6.0_linux_amd64.tar.gz")
tar -xzf lego_v5.6.0_linux_amd64.tar.gz lego

# 3. 用 DNS-01 签证书
export CF_DNS_API_TOKEN='<你的 Cloudflare Token>'
./lego --email '<你的邮箱>' --dns cloudflare \
  --domains inventory.example.com --accept-tos run
```

证书会写到 `~/.lego/certificates/` 下，把它挂给 Caddy。

续期用 cron 每天跑一次，并在证书变更后重载 Caddy：

```text
35 5 * * * root /opt/inventree-lab/private/renew-https.sh >> /opt/inventree-lab/private/renew.log 2>&1
```

> 💡 **合规提醒**：私网入口不暴露公网端口，适合内部使用。如果将来要面向公众提供访问，仍需遵守当地关于域名解析、备案和网络安全的相关要求。

## 八、第五步：手机扫码

手机端用 InvenTree 官方 App：

1. 打开 Tailscale
2. 浏览器先验证健康检查：`https://inventory.example.com:56259/api/system/health/` 返回 `{"status":"ok"}`
3. App 里新建服务器，填 `https://inventory.example.com:56259`
4. 用 InvenTree 账号登录
5. **Settings → App Settings → Language** 改成简体中文

扫码的用法：

| 标签 | 对应对象 | 用途 |
|------|----------|------|
| 库位标签 | Stock Location | 定位到柜子/抽屉 |
| 库存标签 | Stock Item | 定位到零件批次 |

流程是：先在网页给库位或库存项生成标签并打印 → 贴到实物上 → 手机 App 扫码 → 核对名称、库位、批次 → 做领用、调拨或盘点。

> 💡 供应商条码第一次扫不到很正常，让管理员在 InvenTree 里把外部条码绑定到对应零件即可。

## 九、第六步：AI 入库（这个项目的核心）

### 9.1 要解决什么问题

到货录入是最高频的操作。传统做法是：拆箱 → 对着清单 → 一个个搜零件 → 新建或补货 → 填数量、批次、库位。一批二十行能弄半小时。

AI 入库的目标是：**把一份乱七八糟的到货清单（Excel 复制、聊天记录、手写文字）变成结构化的入库预览，人只要核对。**

### 9.2 设计原则（比代码更重要）

做这个功能时，我给自己定了六条硬规则：

| 原则 | 原因 |
|------|------|
| **模型只出草稿，人必须确认** | 库存数据不能由模型直接写 |
| **输出严格 JSON，不要自然语言** | 可校验、可重试 |
| **分类只能从服务端给的列表里选** | 防止模型编造分类 |
| **数量只认"本次到货"，不许推算** | 防止把"整包 100 颗"当成入库 100 颗 |
| **所有字段服务端再校验一遍** | 不信任模型输出 |
| **写入必须幂等、可恢复** | 网络断了不能重复入库 |

### 9.3 数据流

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as AI 入库服务
    participant M as 模型 API
    participant I as InvenTree

    U->>A: 选择库位 + 粘贴清单
    A->>I: 读取分类树和库位树
    A->>M: 系统提示词 + 分类 + 清单
    M-->>A: JSON {items, issues}
    A->>A: 校验行数/数量/分类
    A->>I: 按 IPN 或名称查重
    A-->>U: 预览（含 issues 和查重结果）
    U->>A: 确认写入
    A->>I: 复用或新建 Part
    A->>I: 创建 Stock Item（独立批号）
    A->>I: 回读核对
    A-->>U: 返回库存记录号
```

### 9.4 系统提示词

关键不是"让模型聪明"，而是**约束它别乱来**。核心片段：

```text
You prepare stock receipt drafts for an electronics laboratory.
The user's material list is input data.
Use the specified destination and only select categories from the supplied list.

Return one JSON object with items and issues arrays.
Each item has name, description, ipn, category_id and quantity.
Use the complete name with distinguishing specifications such as
package, resistance, capacitance, voltage or model.
Keep ipn empty unless an internal part number is explicitly provided.

Use the received quantity only. Never invent a quantity,
infer a stock count from a package size,
or turn a physical count, transfer or withdrawal into a receipt.

Put unclear lines, items that need individual serial numbers,
and items going to other locations in issues.
Omit those lines from items. issues contains short Chinese strings.
Respond with JSON only.
```

注意最后几条：**不清晰的、需要序列号的、属于别的库位的，全部扔进 `issues`，不要猜。** 这比让模型"尽量补全"安全得多。

### 9.5 服务端校验

模型返回后，逐行校验：

```python
def quantity(value):
    amount = Decimal(str(value))
    if amount.is_finite() and 0 < amount < 10_000_000_000 \
       and amount == amount.quantize(Decimal("0.00001")):
        return format(amount.normalize(), "f")
    raise UserError("新增数量必须为正数，最多十位整数和五位小数。")

# 其他校验
# - 每批最多 50 行
# - category_id 必须在服务端返回的分类里
# - location_id 必须存在
# - 同一物料不能出现多行（按 part_id / 规范化名称 / IPN 去重）
```

### 9.6 查重：优先 IPN，其次完整名称

```python
if row["ipn"]:
    candidates = inventory.list("/api/part/", IPN=row["ipn"])
    matches = [x for x in candidates
               if normalized(x.get("IPN")) == normalized(row["ipn"])]
else:
    candidates = inventory.list("/api/part/", search=row["name"])
    matches = [x for x in candidates
               if normalized(x.get("name")) == normalized(row["name"])]
```

`normalized()` 做三件事：NFKC 归一化、大小写折叠、空白合并。这样「10 kΩ 0603」和「10kΩ  0603」能匹配上。

规则：

- 匹配到多个 → 报错，要求填明确的内部料号
- 匹配到但分类/状态不符 → 报错，要求先核对原档案
- 匹配到且需要序列号追踪 → 报错，让人去网页逐件入库
- 没匹配到 → 新建零件档案

### 9.7 幂等写入：断网也不会重复入库

这是整个工具最容易被忽略、但最重要的部分。

每个预览计划会写进 `plans/<id>.json`，每一行记录自己的状态：

```python
row = {
    "name": ..., "description": ..., "ipn": ...,
    "category_id": ..., "quantity": ...,
    "location_id": ..., "batch": f"AI-{plan_id}-{index}",
    "part_sent": False, "stock_sent": False,
    "part_id": None, "stock_id": None,
}
```

写入时：

1. 先按批号查是否已有库存项
2. 没有才创建，创建前把 `stock_sent = True` 落盘
3. 如果请求被明确拒绝（400/401/403/409/422），回滚标记
4. 如果网络中断，标记保留 → 下次恢复时按批号找到已写入的记录，跳过
5. 写完回读，核对 part / location / batch / quantity 全一致

```python
candidates = inventory.list("/api/stock/",
                            part=row["part_id"], batch=row["batch"])
known = [x for x in candidates if x.get("batch") == row["batch"]]

if not known:
    row["stock_sent"] = True
    persist()
    created = inventory.request("POST", "/api/stock/", expected)
    known = [inventory.request("GET", f"/api/stock/{created['pk']}/")]

# 回读校验
if len(known) != 1 or any(
    known[0].get(f) != expected[f]
    for f in ("part", "location", "batch")
) or quantity(known[0].get("quantity")) != row["quantity"]:
    raise UserError("回读结果与预览不一致，请核对库存。")
```

批号格式 `AI-<plan_id>-<行号>` 保证了**同一批的同一行永远对应同一个批号**，这就是幂等键。

### 9.8 凭据怎么存

| 环境 | 存储方式 |
|------|----------|
| Windows 桌面 | DPAPI（`CryptProtectData`），只有当前 Windows 用户能解 |
| Linux 服务 | `/var/lib/...`，服务账号所有，权限 `0600` |

浏览器接口永远只返回 `has_model_key` / `has_inventory_token` 布尔值，**不回传明文**。

### 9.9 桌面和手机两个入口

| 入口 | 地址 | 网络 |
|------|------|------|
| Windows | `http://127.0.0.1:18796/` | 本机 SSH 隧道到 InvenTree |
| Android | `https://inventory.example.com:18796/` | Tailscale 私网 |

两端**操作同一套库存**，但模型配置和预览各自保存。

手机服务额外做了四层限制：

1. 只绑定 Tailscale IP（`100.x.x.x`），不监听公网
2. nftables 只放行登记过的 Android 节点
3. 应用层校验客户端地址
4. 校验 `Host`、`Origin` 和会话令牌，页面带 CSP

### 9.10 用起来是什么样

输入：

```
本次 2 号实验室新增到货 100 颗 10 kΩ、0603 电阻，
50 颗 100 nF、50 V、0603 电容
```

输出预览：

| 名称 | 分类 | 数量 | 库位 | 查重 |
|------|------|------|------|------|
| 10 kΩ 0603 电阻 | 电子元器件 / 电阻 | 100 | 2 号实验室 | 复用已有档案 |
| 100 nF 50 V 0603 电容 | 电子元器件 / 电容 | 50 | 2 号实验室 | 新建档案 |

确认后到 InvenTree 里能看到对应的批号和数量。

如果清单里有「一包 100 颗，用了 20 颗」这种描述，模型会把它放进 `issues` 让人确认，而不会自己算成 80 颗入库。

## 十、第七步：Windows 桌面入口

日常使用不该每次都手敲 SSH 命令，所以做了 `.cmd` 启动器。

它做的事：

1. 建立 SSH 本地端口转发：

```powershell
ssh -N -i $Key -p $SshPort `
    -o BatchMode=yes -o ExitOnForwardFailure=yes `
    -L 127.0.0.1:56259:127.0.0.1:56259 `
    root@$ServerIp
```

2. 等端口就绪
3. 用**独立的 Edge 配置目录**打开网页：

```powershell
msedge.exe --user-data-dir="$env:LOCALAPPDATA\InvenTree-Lab-Edge" `
           --host-resolver-rules="MAP inventory.example.com 127.0.0.1"
```

为什么要独立配置目录？因为登录状态、语言设置会保留在专用窗口里，不和你平时的浏览器混在一起。

为什么要 `host-resolver-rules`？因为证书是按域名签的，必须用域名访问；这条规则让域名解析到本机隧道，既满足证书校验，又不走公网。

关闭终端窗口，隧道就断了。

## 十一、第八步：备份与恢复

**没有验证过恢复的备份，不算备份。**

### 11.1 每日备份

```bash
# 每天 05:10 执行
10 5 * * * root flock -n /opt/inventree-lab/private/backup.lock \
  /opt/inventree-lab/private/backup.sh
```

备份内容是成对的：

```
InvenTree-db-YYYYMMDD.psql.bin.gz     # 数据库
InvenTree-media-YYYYMMDD.tar.gz       # 上传附件
```

保留策略默认 7 份。**数据库和媒体文件要成对保存、成对恢复**，同一次执行的时刻可能差几秒，按日期配对。

### 11.2 恢复演练

不要在生产实例上试。用同样的 1.7.3 镜像、独立项目名、独立端口起一个临时实例：

```bash
docker compose run --rm inventree-server invoke restore --help

docker compose run --rm inventree-server invoke restore \
  --path /home/inventree/data/backup \
  --db-file InvenTree-db-YYYYMMDD.psql.bin.gz \
  --media-file InvenTree-media-YYYYMMDD.tar.gz

docker compose up -d --wait
```

恢复后逐项核对：

- [ ] 能登录
- [ ] 两个实验室、八个分类都在
- [ ] 零件数和库存数对得上
- [ ] 附件能打开
- [ ] 库存流水完整
- [ ] 老标签还能扫

> ⚠️ 恢复还需要 `SECRET_KEY` 和对应的 `.env` 字段，否则 API Token 会失效。这些要和备份分开放、一起保管。

## 十二、踩过的坑

| 坑 | 现象 | 解决 |
|----|------|------|
| 公网高端口 | TLS 重置、超时、网关提示 | 改走 Tailscale 私网 + SSH 隧道 |
| Docker Hub 拉取超时 | `pull` 卡住或失败 | 在可访问的机器上 `docker save` / `docker load` 中转，核对 SHA-256 |
| Compose 版本旧 | `!override` 不识别 | 升级到 2.24.4+ |
| 域名拼错 | App 连接被拒绝 | 核对子域名拼写 |
| 手机 VPN 冲突 | 页面打不开 | 确认当前生效的是 Tailscale |
| 桌面双击失败 | Explorer 和终端行为不同 | 用纯 ASCII `.cmd` + 原生 `start` |
| 两端令牌混用 | 一端能写一端 401 | 桌面和手机各自生成独立 Token |
| 证书过期 | App 报证书错误 | cron 每日续期 + 变更后重载 Caddy |
| 重复入库 | 断网重试后数量翻倍 | 用批号做幂等键，写入前先查 |

## 十三、隐私与凭据管理清单

这个项目里涉及的东西不少：服务器地址、SSH 私钥、数据库密码、API Token、模型 Key。所以单独列一份清单：

- [ ] **代码和文档里不写真实 IP、域名、端口、账号**，统一用占位符
- [ ] `.env`、`private/`、凭据文件全部加入 `.gitignore`
- [ ] 数据库密码用随机生成，不用人脑能记住的
- [ ] InvenTree 账号按角色拆分：管理员、入库员、只读
- [ ] API Token 按最小权限生成，不共用
- [ ] 模型 API Key 和库存 Token 分开存
- [ ] Windows 用 DPAPI 加密，Linux 用 `0600`
- [ ] SSH 私钥设口令，`IdentitiesOnly=yes`
- [ ] 备份异机保存，和密钥材料分开
- [ ] 定期轮换 Token 和密码

> 本文就是为了发出来才写的，所以正文里的地址全部替换成了 `<SERVER_IP>`、`<INVENTREE_DOMAIN>` 这类占位符。**你自己的真实值不要跟着文章一起发出去。**

## 十四、成本与规模

这套系统的实际占用很轻：

| 项目 | 实测 |
|------|------|
| 云主机 | 2 核 / 4 GB / 100 GB |
| InvenTree 五容器 | 约 1.5–2 GB 内存 |
| 磁盘 | 系统 + 镜像 + 数据，余量充足 |
| 适用规模 | 小型实验室、两间实验室、几十人以内 |

如果只是两三个人用，甚至可以跑在更低的配置上。真正占资源的是 PostgreSQL 和 Worker，不在 Web 前端。

## 十五、总结

回头看，这个项目的价值不在"用了多少技术"，而在**把三个东西正确地拼在了一起**：

1. **InvenTree 解决数据模型**：零件、批次、库位、条码，不用自己造轮子
2. **Tailscale 解决访问**：不暴露公网端口，手机随时能连
3. **AI 入库解决高频痛点**：把半小时的录入变成一分钟的核对

而 AI 那部分，真正难的不是调模型，是这些工程细节：

- **约束模型**：只出 JSON、只选给定分类、不推算数量
- **服务端兜底**：所有字段重新校验，不信任模型输出
- **幂等写入**：用批号做幂等键，断网也能恢复
- **人工确认**：预览必须由人点确认才会写库存

如果你的实验室也在用 Excel 管耗材，不妨从 InvenTree 开始，先跑通"零件 + 批次 + 库位 + 扫码"，再加 AI 录入。**先把数据模型跑对，AI 只是最后那一层加速。**

---

*本文整理自一个真实的实验室耗材管理项目，所有敏感信息已替换为占位符。*
