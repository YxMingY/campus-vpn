# 利用Wireguard实现自建校园网VPN

ps: 建议先阅读附录，了解Wireguard以及ip命令

## 场景与目的

场景：

- 宿舍一台Openwrt路由器，可访问公网，但不能被公网直接访问
- 一台公网服务器 Ubuntu 22.04 +
- 客户端（如安卓手机）

预期功能：

- 客户端的全部流量，经由公网服务器转发给宿舍路由器，再由宿舍路由器作为出口节点，代理所有网络请求

### 核心拓扑与数据流向

1. **客户端 (10.66.66.3)**：发起请求，目标互联网。
2. **公网服务器 (10.66.66.1)**：作为**中继（Relay）**。它接收客户端的加密包，解密后，通过 WireGuard 隧道转发给 OpenWrt。
3. **OpenWrt (10.66.66.2)**：作为**出口网关（Exit Node）**。它接收来自服务器的流量，进行 **NAT (Masquerade)**，然后通过它自己的 WAN 口访问互联网。

**关键点：**

- 客户端不需要知道 OpenWrt 的真实位置，它只连服务器。
- 服务器需要配置**策略路由**，把客户端的流量“踢”给 OpenWrt。
- OpenWrt 需要开启 **IP 转发** 和 **NAT**。

## 操作流程

### 一. 安装Wireguard并在各个机器上生成公钥/私钥

#### 1. Openwrt

```
opkg update
opkg install wireguard-tools kmod-wireguard luci-app-wireguard
```

如果你用的是新版 OpenWrt（22+），模块名可能已经集成，照装即可。

生成公钥和私钥：

```
wg genkey | tee private.key | wg pubkey > public.key
```

记下来

#### 2. 公网服务器 Ubuntu Server 22.04

```bash
apt update
apt install -y wireguard iptables-persistent
```

生成公钥和私钥：

```
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
```

查看：

```
cat /etc/wireguard/server.key
cat /etc/wireguard/server.pub
```

记下来：

- `server.key` → **服务器私钥**
- `server.pub` → **服务器公钥**

#### 3. 安卓/Windows客户端

[https://www.wireguard.com/install](https://www.wireguard.com/install/)

以安卓为例：

手动添加配置

- 名称：任意
- 私钥：点击🔄按钮（自动生成公、私钥）
- **记录公钥**，等会要填
- 局域网IP地址：`10.66.66.3`
- DNS服务器：可以填个114.114.114.114
- 保存

> 我发现安卓APP无法复制自己生成的公钥。
>
> 我们可以由服务器帮安卓生成一对公、私钥，再给安卓填入。
>
> 或者用扫描二维码导入，见后文“自动化添加客户端”

### 二. 配置公网服务器 (10.66.66.1) —— 中继节点

#### 配置wireguard

将以下内容保存到/etc/wireguard/wg0.conf中：

```ini
[Interface]
ListenPort = 51820
PrivateKey = 替换为公网服务器私钥

# ======================
# OpenWrt
# ======================
[Peer]
PublicKey = 替换为Openwrt的公钥
AllowedIPs = 0.0.0.0/0

# ======================
# 家里客户端（Windows / Android）
# ======================
[Peer]
PublicKey = 由客户端生成公钥，替换
AllowedIPs = 10.66.66.3/32

```

#### 开放 UDP 51820（阿里云）

##### 1️⃣ 系统防火墙（Ubuntu）

```
iptables -A INPUT -p udp --dport 51820 -j ACCEPT
iptables-save > /etc/iptables/rules.v4
```

##### 2️⃣ 阿里云安全组（必须确认）

在 **阿里云控制台**：

- 入方向规则
- 放行：
  - 协议：UDP
  - 端口：51820
  - 来源：0.0.0.0/0

#### 编写启动/关闭脚本，配置本机路由表

创建两个脚本文件：

1. start.sh

```bash
#!/bin/bash
set -e

WG_IF="wg0"
WG_ADDR="10.66.66.1/24"
EXIT_TABLE_ID=100
EXIT_TABLE_NAME="exit2"
CLIENT_IP="10.66.66.0/24"
NEXT_HOP="10.66.66.2"
WG_CONF="/etc/wireguard/wg0.conf"

echo "[1] 开启 IPv4 转发"
sysctl -w net.ipv4.ip_forward=1 >/dev/null

echo "[2] 确保 WireGuard 接口存在"
if ! ip link show "$WG_IF" &>/dev/null; then
    ip link add "$WG_IF" type wireguard
fi

echo "[3] 加载 WireGuard 配置"
wg setconf "$WG_IF" "$WG_CONF"

echo "[4] 确保接口地址存在"
if ! ip addr show dev "$WG_IF" | grep -q "$WG_ADDR"; then
    ip address add "$WG_ADDR" dev "$WG_IF"
fi

echo "[5] 启动接口"
ip link set mtu 1420 up dev "$WG_IF"

echo "[6] 确保路由表存在"
if ! grep -qE "^[[:space:]]*$EXIT_TABLE_ID[[:space:]]+$EXIT_TABLE_NAME\$" /etc/iproute2/rt_tables; then
    echo "$EXIT_TABLE_ID $EXIT_TABLE_NAME" >> /etc/iproute2/rt_tables
fi

echo "[7] 添加策略路由规则（仅 10.66.66.0/24 生效）"
if ! ip rule show | grep -q "from $CLIENT_IP lookup $EXIT_TABLE_NAME"; then
    ip rule add from "$CLIENT_IP" table "$EXIT_TABLE_NAME"
fi

echo "[8] 添加策略路由默认出口（.1 → .2）"
if ! ip route show table "$EXIT_TABLE_NAME" | grep -q "^default via $NEXT_HOP dev $WG_IF"; then
    ip route add default via "$NEXT_HOP" dev "$WG_IF" table "$EXIT_TABLE_NAME"
fi

echo "[9] 配置 iptables 转发规则"

# wg0 -> wg0 允许
if ! iptables -C FORWARD -i "$WG_IF" -o "$WG_IF" -j ACCEPT 2>/dev/null; then
    iptables -A FORWARD -i "$WG_IF" -o "$WG_IF" -j ACCEPT
fi

# 已建立连接回包
if ! iptables -C FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT 2>/dev/null; then
    iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
fi

echo "✅ WireGuard 中继节点 (.1 → .2 出口) 配置完成"
```

2. stop.sh

```bash
#!/bin/bash
set -e

WG_IF="wg0"
EXIT_TABLE_NAME="exit2"
CLIENT_IP="10.66.66.0/24"

echo "[1] 删除 iptables 转发规则（如存在）"

iptables -C FORWARD -i "$WG_IF" -o "$WG_IF" -j ACCEPT 2>/dev/null \
  && iptables -D FORWARD -i "$WG_IF" -o "$WG_IF" -j ACCEPT || true

iptables -C FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT 2>/dev/null \
  && iptables -D FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT || true


echo "[2] 删除策略路由规则（from $CLIENT_IP）"

ip rule show | grep -q "from $CLIENT_IP lookup $EXIT_TABLE_NAME" \
  && ip rule del from "$CLIENT_IP" table "$EXIT_TABLE_NAME" || true


echo "[3] 清空并删除策略路由表 $EXIT_TABLE_NAME（如存在）"

ip route flush table "$EXIT_TABLE_NAME" 2>/dev/null || true


echo "[4] 关闭 WireGuard 接口（如存在）"

if ip link show "$WG_IF" &>/dev/null; then
    ip link set dev "$WG_IF" down
fi


echo "[5] 删除 WireGuard 接口（如存在）"

if ip link show "$WG_IF" &>/dev/null; then
    ip link del "$WG_IF"
fi


echo "[6] （可选）关闭 IPv4 转发（⚠️ 仅当你确认系统不再需要）"
# ⚠️ 如果这台机器还承担其他路由功能，请不要执行
# sysctl -w net.ipv4.ip_forward=0

echo "🧹 WireGuard 相关配置已清理完成"
```

顾名思义，前者用来启动，后者用来停止

- **不要使用wg-quick命令，这会使0.0.0.0 -> wg0 被写入本机路由表，导致网络崩坏**

```bash
chmod +x start.sh stop.sh
./start.sh
```

**于是，服务器端配置完成**

为了方便理解启动脚本干了什么，我们来看简化版的start.sh:
```bash
#!/bin/bash

# ============================================================
# 1. 打开内核 IPv4 转发能力
#   允许本机像“路由器”一样，把一个接口收到的包转发到另一个接口
============================================================
sysctl -w net.ipv4.ip_forward=1
# ============================================================
# 2. 放行 WireGuard 接口之间的转发（新连接）
#  允许从 wg0 进入、再从 wg0 发出的转发流量
# ============================================================
iptables -A FORWARD -i wg0 -o wg0 -j ACCEPT
# ============================================================
# 3. 放行“已建立连接”的回程流量
#  允许已经建立的连接、或相关连接的回包通过
# ============================================================
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
# ============================================================
# 4. 在内核中创建一个名为 wg0 的 wireguard 网络设备
# ============================================================
ip link add wg0 type wireguard
# ============================================================
# 5. 将 WireGuard 配置加载到 wg0 接口
# ------------------------------------------------------------
# 作用：
#   只加载 WireGuard 协议相关内容：
#   - PrivateKey
#   - Peer
#   - PublicKey
#   - AllowedIPs
#
# 注意：
#   wg setconf ❌ 不认识 Address
#   IP 地址必须用 ip address 单独配置
#
# 本质上：
#   这是“协议层配置”，不是“网络层配置”
# ============================================================
wg setconf wg0 /etc/wireguard/wg0.conf
# ============================================================
# 6. 给 wg0 分配 IPv4 地址
#  给本机的 wg0 接口配置隧道内 IP
#  这是一个标准的三层地址配置
# ============================================================
ip -4 address add 10.66.66.1/24 dev wg0
# ============================================================
# 7. 设置 MTU 并启用接口
#  真正把接口“拉起来”，开始收发包
# ============================================================
ip link set mtu 1420 up dev wg0
# ============================================================
# 8. 注册一个策略路由表（如不存在）
#  在 /etc/iproute2/rt_tables 中注册一个名字为 exit2 的表
#  表编号：100   表名字：exit2
# ============================================================
grep -q "exit2" /etc/iproute2/rt_tables || echo "100 exit2" >> /etc/iproute2/rt_tables
# ============================================================
# 9. 添加策略路由规则（基于源地址）
#   只要“源 IP 是 10.66.66.0/24 的包”
#   → 使用 exit2 这张路由表
# ============================================================
ip rule add from 10.66.66.0/24 table exit2
# ============================================================
# 10. 在 exit2 路由表中指定默认出口
#   对于“来自 10.66.66.0/24 的流量”
#   默认下一跳是 10.66.66.2（通过 wg0）
#   但这个设置不会影响10.66.66.0/24内部之间的通信
# 最终路径：
#   .3 → .1 → .2 → Internet
#
# 而：
#   .1 自己的流量仍走 main 表，不受影响
# ============================================================
ip route add default via 10.66.66.2 dev wg0 table exit2
```



### 三. 配置 OpenWrt (10.66.66.2) —— 出口节点

#### 1.  在 LuCI 中配置

浏览器访问 OpenWrt 管理界面：

```
网络 → 接口 → 添加新接口
```

- 名称：`wg0`
- 协议：`WireGuard VPN`

##### 基本设置

- 私钥：**自己的PrivateKey**
- 本地地址：`10.66.66.2/24`
- 监听端口：可留空（客户端）

------

#### 2. 添加 Peer（公网服务器）

在 `wg0` → **Peers** → 添加：

- 公钥：**公网服务器的公钥**
- Endpoint：`公网服务器IP:51820`
- Allowed IPs：`10.66.66.0/24`
- Persistent Keepalive：`25`  （这一项使得Openwrt会主动向Server发送心跳包，以保证NAT有效）

- **路由允许的IP **: **取消勾选**

OpenWrt 需要做两件事：

1. 允许 WireGuard 接口转发流量到 WAN 口。
2. 对来自 WireGuard 的流量做 NAT。

#### 3. 确保 IP 转发已开启

在 OpenWrt 中，默认通常已开启。你可以检查 `/etc/sysctl.conf` 或直接在 LuCI 界面确认 `Netfilter Connection Tracking` 相关选项已启用。

#### 4. 配置防火墙/NAT (关键)

让来自 `wg0` (WireGuard 接口) 的流量，在经过 `wan` 口时进行伪装。

我们由于这个行为与正常上网时lan区域相同，我们把wg0也划归到lan区域：

```
网络 → 防火墙 → 区域 → lan → 编辑 → 涵盖的网络 → 添加勾选"wg0"
```

随后我们检查wan区域的“IP动态伪装”已经勾选即可

 

### 第三步：配置客户端 (10.66.66.3) —— 用户端

仍然以刚刚的安卓为例：

我们打开刚刚保存的配置

- 添加节点
- 公钥：`公网服务器的公钥`
- 连接保活间隔：`25s`
- 对端：`公网服务器的ip:51820`
- 路由的IP地址(段)：`0.0.0.0/0`
- 保存

理论上，现在已经可以使用了。



## 原理解释

当客户端(10.66.66.3)启动VPN以后，客户端填写的Peer的`路由的IP地址=0.0.0.0/0`将会写入客户端设备的默认路由。因此客户端的所有**IP数据报**均会交给wg0接口，wg0将其使用**自己的私钥+对方的公钥**进行加密，并通过**UDP**的方式发给**公网服务器**。

公网服务器收到客户端来的UDP包，利用**自己的私钥+各个Peer的公钥**逐一组合尝试解密，解密成功后 查看**源IP，并检验是否在该Peer的Allowed IP内**，若不在则丢弃，若在，则记录**对应Peer**的**EndPoint**即**实际的IP:端口**，并根据**目的IP**决定下一步。

在我们的场景中，**目的IP**是客户端想要访问的资源地址(如1.1.1.1)，则公网服务器的转发规则(ip rule add from 10.66.66.3 table exit2，ip route add default via 10.66.66.2 dev wg0 table exit2)生效，将这个IP数据报（源 `10.66.66.3`，目的 `1.1.1.1`）重新交给 WireGuard 内核模块。根据 `exit2` 路由表，该包被发往 Peer `10.66.66.2` (OpenWrt)。WireGuard 使用**服务器的私钥**和 **OpenWrt 的公钥**对该数据进行**第二次加密**，并通过 UDP 发送给 OpenWrt。

OpenWrt收到该包，经历相同的解密、检验Allowed IP，检查防火墙规则，发现该数据包来自 `wg0` 接口且需要转发到 `wan` 接口。由于配置了 **Masquerade (伪装)**，OpenWrt 会将数据包的**源 IP** 从 `10.66.66.3` 修改为 **OpenWrt WAN 口的公网 IP**（例如 `203.0.113.5`）。同时，它会记录这条连接的状态（Conntrack），以便知道回来的包该发给谁。

OpenWrt 将修改后的数据包（源 `203.0.113.5`，目的 `1.1.1.1`）通过物理 WAN 口发送到互联网。对于目标网站 `1.1.1.1` 来说，它看到的请求完全来自 OpenWrt 的公网 IP，完全不知道背后还有一个客户端 `10.66.66.3` 和一台公网服务器 `39.105.55.204`。

**回包流程（逆向）**：

- 互联网返回的数据包（源 `1.1.1.1`，目的 `203.0.113.5`）到达 OpenWrt 的 WAN 口。
- OpenWrt 根据 Conntrack 表识别出这是之前那个连接的回应，将**目的 IP** 还原为 `10.66.66.3`，**源 IP** 保持 `1.1.1.1`。
- OpenWrt 查找路由，发现去往 `10.66.66.3` 需要通过 `wg0` 接口（因为之前在 Peer 配置中 AllowedIPs 包含了 `10.66.66.3`，或者通过策略路由/主路由表指向 wg0）。
- OpenWrt 使用**自己的私钥**和**服务器的公钥**加密数据包，发送给公网服务器。
- 公网服务器收到后，解密发现目的是 `10.66.66.3`，查路由表发现该 IP 属于客户端 Peer，于是使用**服务器的私钥**和**客户端的公钥**再次加密，发送给客户端。
- 客户端解密，收到来自 `1.1.1.1` 的响应，通信完成



## 自动化添加客户端

**依赖安装**

```
apt install -y qrencode
```

---

`addclient.sh`

```bash
#!/bin/bash
set -euo pipefail

SERVER_IP=$(curl -s https://ipinfo.io/ip)

# 检查是否获取成功
if [[ -z "$SERVER_IP" ]]; then
    echo "❌ 无法获取公网 IP，请检查网络连接或手动设置 SERVER_ENDPOINT"
    exit 1
fi

WG_IF="wg0"
WG_CONF="/etc/wireguard/wg0.conf"
SERVER_PUBKEY=$(wg show "$WG_IF" public-key)
SERVER_ENDPOINT="${SERVER_IP}:51820"
# SERVER_ENDPOINT="<你的公网IP>:51820"
DNS_SERVER="114.114.114.114"

CLIENT_IP=""
CLIENT_PUBKEY=""
GEN_QR=0

# 参数解析
for arg in "$@"; do
  case "$arg" in
    --qr) GEN_QR=1 ;;
    *)
      if [[ -z "$CLIENT_IP" ]]; then
        CLIENT_IP="$arg"
      elif [[ -z "$CLIENT_PUBKEY" ]]; then
        CLIENT_PUBKEY="$arg"
      fi
      ;;
  esac
done

if [[ -z "$CLIENT_IP" ]]; then
  echo "用法: $0 <client_ip> [client_public_key] [--qr]"
  exit 1
fi

CLIENT_CIDR="$CLIENT_IP/32"

# IP 冲突检测
if grep -qE "AllowedIPs\s*=\s*$CLIENT_CIDR" "$WG_CONF"; then
  echo "❌ IP $CLIENT_CIDR 已存在"
  exit 1
fi

# 自动生成密钥
if [[ -z "$CLIENT_PUBKEY" ]]; then
  CLIENT_PRIVKEY=$(wg genkey)
  CLIENT_PUBKEY=$(printf "%s" "$CLIENT_PRIVKEY" | wg pubkey)
  echo "🔐 为客户端生成了新的密钥对"
  echo "================================"
  echo "PrivateKey = $CLIENT_PRIVKEY"
  echo "PublicKey  = $CLIENT_PUBKEY"
  echo "================================"
  echo
else
  CLIENT_PRIVKEY=""
fi

# 在线加入
wg set "$WG_IF" peer "$CLIENT_PUBKEY" allowed-ips "$CLIENT_CIDR" persistent-keepalive 25

# 写入配置
cat >> "$WG_CONF" <<EOF

[Peer]
PublicKey = $CLIENT_PUBKEY
AllowedIPs = $CLIENT_CIDR
EOF

echo "✅ 客户端已添加: $CLIENT_CIDR"

# 生成二维码
if [[ "$GEN_QR" -eq 1 ]]; then
  if [[ -z "$CLIENT_PRIVKEY" ]]; then
    echo "⚠️ 未生成二维码（服务器未掌握客户端私钥）"
    exit 0
  fi

  CLIENT_CONF=$(mktemp)

  cat > "$CLIENT_CONF" <<EOF
[Interface]
PrivateKey = $CLIENT_PRIVKEY
Address = $CLIENT_CIDR
DNS = $DNS_SERVER

[Peer]
PublicKey = $SERVER_PUBKEY
Endpoint = $SERVER_ENDPOINT
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
EOF

  echo
  echo "📱 Android WireGuard 扫码导入："
  qrencode -t ansiutf8 < "$CLIENT_CONF"

  rm -f "$CLIENT_CONF"
fi
```

**使用方式**

```
wg-add-client.sh 10.66.66.20 --qr
```

或：

```
wg-add-client.sh 10.66.66.21 CLIENT_PUBKEY --qr
```

---

`delclient.sh`

```bash
#!/bin/bash
set -euo pipefail

WG_IF="wg0"
WG_CONF="/etc/wireguard/wg0.conf"

TARGET="${1:-}"

if [[ -z "$TARGET" ]]; then
  echo "用法: $0 <client_ip | client_ip/32 | client_public_key>"
  exit 1
fi

# 统一 IP 形式
if [[ "$TARGET" =~ ^([0-9]+\.){3}[0-9]+$ ]]; then
  TARGET_IP="$TARGET/32"
elif [[ "$TARGET" =~ ^([0-9]+\.){3}[0-9]+/32$ ]]; then
  TARGET_IP="$TARGET"
else
  TARGET_IP=""
fi

DEL_PUBKEY=""

# ---------- 查找 PublicKey ----------
DEL_PUBKEY=$(awk -v ip="$TARGET_IP" -v key="$TARGET" '
  $1=="[Peer]" { pub=""; allow=""; next }
  $1=="PublicKey" { pub=$3 }
  $1=="AllowedIPs" {
    if (ip != "" && $3==ip) print pub
  }
  END {
    if (ip=="" && key ~ /^[A-Za-z0-9+/]{43}=$/) print key
  }
' "$WG_CONF")

if [[ -z "$DEL_PUBKEY" ]]; then
  echo "❌ 未找到对应客户端"
  exit 1
fi

# ---------- 校验 PublicKey ----------
if [[ ! "$DEL_PUBKEY" =~ ^[A-Za-z0-9+/]{43}=$ ]]; then
  echo "❌ 提取到非法 PublicKey：$DEL_PUBKEY"
  exit 1
fi

echo "🔍 找到客户端"
echo "   PublicKey: $DEL_PUBKEY"

# ---------- 运行态移除 ----------
if wg show "$WG_IF" peers | grep -qx "$DEL_PUBKEY"; then
  wg set "$WG_IF" peer "$DEL_PUBKEY" remove
  echo "🧹 已从运行态移除"
else
  echo "ℹ️ 运行态中未发现该 peer（可能未上线）"
fi

# ---------- 配置文件移除 ----------
TMP_CONF=$(mktemp)

awk -v del="$DEL_PUBKEY" '
  $1=="[Peer]" { in_peer=1; buf=$0 ORS; keep=1; next }
  in_peer {
    buf=buf $0 ORS
    if ($1=="PublicKey" && $3==del) keep=0
    if ($0=="") {
      if (keep) printf "%s", buf
      in_peer=0
      buf=""
    }
    next
  }
  { print }
' "$WG_CONF" > "$TMP_CONF"

mv "$TMP_CONF" "$WG_CONF"

echo "🗑 客户端已删除（配置文件 & 运行态）"
echo "   PublicKey: $DEL_PUBKEY"
```

支持两种删除方式（任选）：

```
wg-del-client.sh 10.66.66.10
wg-del-client.sh <client-public-key>
```





## 附录1：Linux下的IP命令

`ip` 命令是 Linux 系统中用于配置和显示网络接口、路由表、邻居表（ARP）、隧道等网络参数的强大工具。它是 `iproute2`软件包的一部分，旨在取代传统的 `ifconfig`、`route`、`arp` 等命令。

### 基本语法结构

```bash
ip [ OPTIONS ] OBJECT { COMMAND | help }
```

- **OBJECT**：你要操作的对象，如 `link`（链路/接口）、`addr`（IP地址）、`route`（路由）、`neigh`（邻居/ARP）等。
- **COMMAND**：对该对象执行的操作，如 `show`（显示）、`add`（添加）、`del`（删除）、`set`（设置）等。

---

### 常用子命令详解

#### 1. `ip link` – 管理网络接口链路层
对应传统命令：`ifconfig -a`（部分功能）

- **查看所有接口状态**：
  ```bash
  ip link show
  # 或简写
  ip l s
  ```
  输出包含接口索引、名称、MAC地址、MTU、状态（UP/DOWN）等。

- **启用/禁用接口**：
  ```bash
  sudo ip link set eth0 up    # 启用 eth0
  sudo ip link set eth0 down  # 禁用 eth0
  ```

- **修改 MAC 地址**：
  ```bash
  sudo ip link set eth0 address 00:11:22:33:44:55
  ```

- **修改 MTU**：
  ```bash
  sudo ip link set eth0 mtu 9000
  ```

> **注意**：`ip link` 操作的是数据链路层（Layer 2），不涉及 IP 地址。

---

#### 2. `ip addr` (或 `ip a`) – 管理 IP 地址
对应传统命令：`ifconfig`

- **查看所有接口的 IP 地址**：
  ```bash
  ip addr show
  # 或简写
  ip a
  ```

- **添加 IP 地址**：
  ```bash
  sudo ip addr add 192.168.1.100/24 dev eth0
  ```

- **删除 IP 地址**：
  ```bash
  sudo ip addr del 192.168.1.100/24 dev eth0
  ```

- **查看特定接口的 IPv4 地址**：
  ```bash
  ip -4 addr show eth0
  ```

> **提示**：一个接口可以有多个 IP 地址（主地址 + 辅助地址）。

---

#### 3. `ip route` (或 `ip r`) – 管理路由表
对应传统命令：`route -n`、`netstat -rn`

这是与你学习的 TCP/IP 协议栈最相关的部分，直接操作内核路由表。

- **查看路由表**：
  ```bash
  ip route show
  # 或简写
  ip r
  ```
  输出示例：
  ```
  default via 192.168.1.1 dev eth0 proto dhcp src 192.168.1.100 metric 100
  192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.100
  ```

- **添加默认网关**：
  ```bash
  sudo ip route add default via 192.168.1.1 dev eth0
  ```

- **添加静态路由**：
  ```bash
  sudo ip route add 10.0.0.0/8 via 192.168.1.254 dev eth0
  ```

- **删除路由**：
  ```bash
  sudo ip route del 10.0.0.0/8
  ```

- **查看特定目标的路由**：
  ```bash
  ip route get 8.8.8.8
  ```
  这会显示内核将如何选择路径到达 `8.8.8.8`，包括使用的源 IP、出口设备、网关等，非常适合调试路由问题。

---

#### 4. `ip neigh` (或 `ip n`) – 管理 ARP/NDP 表
对应传统命令：`arp -a`

管理邻居发现协议（IPv4 用 ARP，IPv6 用 NDP）。

- **查看 ARP 表**：
  ```bash
  ip neigh show
  # 或简写
  ip n
  ```
  状态说明：
  - `REACHABLE`：可达，最近通信过。
  - `STALE`：过期，但可能仍有效。
  - `DELAY`：等待确认。
  - `INCOMPLETE`：正在解析 ARP 请求。

- **手动添加静态 ARP 条目**：
  ```bash
  sudo ip neigh add 192.168.1.1 lladdr 00:11:22:33:44:55 dev eth0 nud permanent
  ```

- **删除 ARP 条目**：
  ```bash
  sudo ip neigh del 192.168.1.1 dev eth0
  ```

---

#### 5. `ip rule` 和 `ip mangle` – 策略路由（Advanced）
对应传统命令：无直接对应，属于高级功能。

Linux 支持基于策略的路由（Policy-Based Routing, PBR），允许根据源地址、TOS、fwmark 等选择路由表，而不仅仅是目的地址。

- **查看规则**：
  ```bash
  ip rule show
  ```

- **添加规则**（例如：来自 192.168.1.100 的流量使用路由表 100）：
  ```bash
  sudo ip rule add from 192.168.1.100 table 100
  ```

---

### 与传统命令对比总结

| 功能          | 传统命令                   | `ip` 命令等价操作              |
| ------------- | -------------------------- | ------------------------------ |
| 查看接口信息  | `ifconfig`                 | `ip addr show`                 |
| 启用/禁用接口 | `ifconfig eth0 up`         | `ip link set eth0 up`          |
| 查看路由表    | `route -n`                 | `ip route show`                |
| 添加默认网关  | `route add default gw ...` | `ip route add default via ...` |
| 查看 ARP 表   | `arp -a`                   | `ip neigh show`                |

---

### 为什么推荐用 `ip` 而不是 `ifconfig`？

1. **功能更全面**：`ifconfig` 已多年未更新，不支持许多现代特性（如 IPv6、策略路由、VLAN、隧道等）。
2. **输出更清晰**：`ip` 的输出格式更结构化，易于脚本解析。
3. **统一接口**：所有网络配置都通过 `ip` 命令完成，无需记忆多个不同工具。
4. **内核同步**：`iproute2` 与 Linux 内核网络子系统紧密集成，能反映最新的内核特性。

---

### 实用技巧

- **使用 `-j` 输出 JSON 格式**（便于脚本处理）：
  ```bash
  ip -j addr show
  ```

- **监控网络变化**：
  ```bash
  ip monitor all
  ```
  这会实时打印网络事件（如接口上下线、路由变化、ARP 更新等），非常适合调试。

- **查看帮助**：
  ```bash
  ip help
  ip addr help
  ```

对于你正在学习的 TCP/IP 协议栈和 Socket 编程，熟练使用 `ip route get` 和 `ip neigh` 能帮助你更好地理解数据包在内核中的转发过程和邻居发现机制。





## 附录2：什么是 WireGuard

一句话：我们可以利用 WireGuard 建立一个**加密的虚拟三层私有网络**（可理解为“虚拟内网”），其底层是使用**公网物理网卡上的 UDP**作为承载传输。

可以将 WireGuard 理解为：

> **在公网 UDP 之上，构建的一张加密的虚拟 IP 网络（Overlay L3 Network）**

在这张虚拟网络中：

- 每个节点都有一个私有 IP（如 `10.66.66.x`）
- 节点之间通过加密隧道点对点通信
- 所有真实数据最终都会被封装为 UDP 包，经公网发送

WireGuard 会在系统中创建一个**虚拟网络接口**（如 `wg0`），并允许我们像配置普通网卡一样：

- 给它分配 IP
- 为它配置路由
- 让应用程序直接向它发送 IP 包

但所有这些 IP 包，都会在离开本机前被 **WireGuard 加密并封装为 UDP**，再通过公网发送。

------

### 一份典型的 WireGuard 配置

下面是一份非常具有代表性的 WireGuard 配置（服务器 / 中心节点）：

```ini
[Interface]
ListenPort = 51820
PrivateKey = 8ICSq7igqxy1+FSncpDmLXs1S/8N+/Gcdlp6SCtri2k=

# ======================
# 办公室 OpenWrt（出口节点）
# ======================
[Peer]
PublicKey = LbHaEPzif1WXWijt4Jq+pCU1Vek8SwS5nZ6J9QJnpgQ=
AllowedIPs = 0.0.0.0/0
Endpoint = x.x.x.x:51820

# ======================
# 家里客户端（Windows / Android）
# ======================
[Peer]
PublicKey = t+EWiZxepXS/JEW47OF3ZdZYVdvU0hY2uZph4l/i51w=
AllowedIPs = 10.66.66.3/32
```

我们将围绕这份配置，来理解 WireGuard 的整体工作方式。

------

### [Interface]：本机在 WireGuard 网络中的“身份”

```ini
[Interface]
ListenPort = 51820
PrivateKey = ...
```

这一段描述的是：**“我是谁”**。

- `PrivateKey`

  - 本机的**私钥**

- `ListenPort`

  - 本机用于接收 WireGuard UDP 数据的端口

  - 本质上就是：

    > “我在这个 UDP 端口上等别人来找我”

当 WireGuard 启动后：

- 系统中会出现一个虚拟接口（如 `wg0`）
- 内核中会打开一个 UDP socket（51820）

------

### [Peer]：虚拟内网中的“对端节点”

每一个 `[Peer]`，都代表：

> **虚拟内网中的一台远端节点**

------

#### Peer ①：办公室 OpenWrt（出口节点）

```ini
[Peer]
PublicKey = LbHaEPzif1WX...
AllowedIPs = 0.0.0.0/0
Endpoint = x.x.x.x:51820
```

- `PublicKey`：对端的公钥

- `AllowedIPs`：这个 peer“负责哪些 IP”

```ini
AllowedIPs = 0.0.0.0/0
```

表示：

> **凡是目的 IP 匹配 `0.0.0.0/0` 的包，都可以交给这个 peer**

- `Endpoint`：这个 peer 在公网的地址

```ini
Endpoint = x.x.x.x:51820
```

表示：

> “给这个 peer 发数据时，应该往哪个公网地址发 UDP”

这是**显式指定 endpoint** 的典型用法。

------

#### Peer ②：家里客户端（Windows / Android）

```ini
[Peer]
PublicKey = t+EWiZxepXS...
AllowedIPs = 10.66.66.3/32
```

这个 peer 的含义是：

- 它在虚拟内网中的 IP 是 `10.66.66.3`
- **只有发往 `10.66.66.3` 的流量，才会交给它**

注意这里没有写 `Endpoint`

- 因为 家里客户端将**主动连接**本机，本机从而**学习EndPoint**

------

### 虚拟网卡 wg0 与系统路由的关系

WireGuard 并不会接管系统的所有路由逻辑，而是**与 Linux / Windows 的原生路由系统协同工作**。

------

#### 1. 系统路由表：决定“包交给哪个接口”

当系统产生一个 IP 包时：

- 内核首先根据**系统路由表**判断：

  > 这个目的 IP 应该从哪个网络接口发出？

例如：

```text
10.66.66.0/24  →  dev wg0
```

这表示：
凡是发往虚拟内网 `10.66.66.0/24` 的流量，都交给 `wg0` 接口。

到这里为止，**WireGuard 还没参与加密**。

------

#### 2. WireGuard 内部的 Peer 路由表（AllowedIPs）

当 IP 包进入 `wg0` 之后，WireGuard 会根据所有 peer 的 `AllowedIPs`：

```text
0.0.0.0/0        → 办公室 OpenWrt
10.66.66.3/32    → 家里客户端
```

进行 **最长前缀匹配**，选出唯一的 peer。

（即10.66.66.3/32优先于10.66.66.3/31）

这一步，你完全可以把它理解为：

> **wg0 内部的一张“加密路由表”**

------

### 数据发送时，真正发生了什么？

当系统发送一个 IP 包时，完整流程如下：

1. **系统路由命中 wg0**
   IP 包被交给 WireGuard 虚拟接口
2. **WireGuard 根据 AllowedIPs 选择 peer**
   决定这个包属于哪个远端节点
3. **WireGuard 加密整个 IP 包**
   - 使用**本机私钥**
   - 结合**目标 peer 的公钥**
   - 派生会话密钥并加密
4. **封装为 UDP 并发送到 Endpoint**
   - 如果 peer 有 `Endpoint`，直接使用
   - 否则使用 WireGuard 已记录的最新地址
   - 加密后的数据被封装进 UDP，通过公网物理网卡发往对端Endpoint地址

------

### Endpoint：既可以配置，也可以“自动学习”

这是 WireGuard 一个非常重要、但容易被忽略的特性。

1. **Endpoint 可以手动指定**

- 常见于：
  - 客户端 → 服务器
  - 固定公网 IP 的节点

配置明确、行为可控。

2. **Endpoint 也可以由 WireGuard 自动学习**

如果某个 peer：

- **主动向你发送了 WireGuard 加密数据**
- 数据能通过密钥验证

那么 WireGuard 会自动认为：

> “这个 UDP 源地址，就是该 peer 当前的 endpoint”

并记录下来，用于后续回包。

这意味着：

- peer 位于 NAT 后也能通信
- IP / 端口变化可以自动适应
- 非常适合：
  - 家庭宽带
  - 移动网络
  - Android / 笔记本

------

### AllowedIPs 的双重作用（路由 + 安全）

`AllowedIPs` 同时承担两种角色：

1. **出方向路由**（前面已经讲过）

   > 这个目的 IP 的包，应该发给哪个 peer？

2. **入方向校验（反欺骗）**

   > 这个 peer 发来的包，源 IP 是否可信？

如果某个 peer 发来的包，其源 IP **不在它自己的 AllowedIPs 中**，WireGuard 会直接丢弃。

因此：

> **AllowedIPs 既是路由规则，也是内建的安全策略。**

------

### 总结一句话

> **WireGuard 通过虚拟网卡把加密通信无缝接入操作系统网络栈：
> 系统路由决定“交给 wg0”，WireGuard 决定“交给哪个 peer”，UDP 负责在公网中把数据送达。**



## 附录3 sysctl.conf

`/etc/sysctl.conf` 是 **Linux 系统的内核参数配置文件**，用来**在系统启动时或手动加载时，设置内核运行行为**。

你可以把它理解为：

> **“不用改内核代码，就能调节 Linux 内核工作方式的配置文件”**

------

### 一句话总结

- `/etc/sysctl.conf`：
  👉 **持久化配置内核参数**
- 对应命令：
  👉 `sysctl`
- 生效对象：
  👉 `/proc/sys/` 下的内核参数

------

### 它具体干什么？

Linux 内核的很多行为（网络、内存、文件系统、安全）都暴露成了“变量”，例如：

```bash
/proc/sys/net/ipv4/ip_forward
/proc/sys/vm/swappiness
```

`sysctl.conf` 就是用来 **统一配置这些变量的默认值**。

格式是：

```ini
内核参数名 = 值
```

例如：

```ini
net.ipv4.ip_forward = 1
```

------

### 常见用途（非常实用）

#### 1️⃣ 网络转发 / 路由（你做代理 / VPN 会用到）

```ini
net.ipv4.ip_forward = 1
```

作用：

- 允许 Linux **像路由器一样转发 IP 包**
- **WireGuard / OpenVPN / Tailscale 必开**

------

#### 2️⃣ TCP 性能 / 连接数优化（服务器常见）

```ini
net.core.somaxconn = 1024
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.tcp_fin_timeout = 15
```

用于：

- 高并发
- 反向代理
- Web 服务

------

#### 3️⃣ 内存管理（Swap、OOM 行为）

```ini
vm.swappiness = 10
vm.overcommit_memory = 1
```

- 控制是否频繁使用 swap
- 影响内存不足时的进程行为

------

#### 4️⃣ 安全相关（防 SYN Flood、IP Spoof）

```ini
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.rp_filter = 1
```

------

### 怎么让它生效？

#### 立即生效（不重启）

```bash
sudo sysctl -p
```

（默认读取 `/etc/sysctl.conf`）

#### 查看某个参数当前值

```bash
sysctl net.ipv4.ip_forward
```

或

```bash
cat /proc/sys/net/ipv4/ip_forward
```

------

### `/etc/sysctl.conf` vs `/etc/sysctl.d/`

现代系统中还有：

```
/etc/sysctl.d/*.conf
```

区别：

| 文件                   | 作用               |
| ---------------------- | ------------------ |
| `/etc/sysctl.conf`     | 全局、传统         |
| `/etc/sysctl.d/*.conf` | 模块化配置（推荐） |

例如：

```bash
/etc/sysctl.d/99-wireguard.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

👉 **生产环境更推荐用 `sysctl.d`**

------

### 什么时候你一定会用到它？

结合你之前的问题（**公网服务器 + 办公室电脑 + 家里电脑做转发/VPN**）👇

你 **100% 会用到**：

```ini
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

否则：

- WireGuard 连上
- 但 **流量不转发**
- 表现为“能 ping 通 VPN，但上不了网”

------

### 一句话比喻

> `/etc/sysctl.conf` 就是 Linux 的「内核控制面板」，
> 改它 = 改系统底层行为。





## 附录4 tcpdump

`tcpdump` 是 Linux/Unix 系统下最强大、最常用的**命令行网络抓包工具**。

它可以捕获经过网卡的数据包，并显示出来。对于网络调试、故障排查、安全分析来说，它是“瑞士军刀”般的存在。

---

### 1. 核心概念：它是怎么工作的？

*   **混杂模式 (Promiscuous Mode)**：默认情况下，网卡只接收发给自己的数据包。`tcpdump` 会让网卡进入“混杂模式”，接收流经该网卡的**所有**数据包。
*   **libpcap**：`tcpdump` 底层依赖 `libpcap库`（Windows 上的 Wireshark 也用它）。
*   **实时性**：它在终端实时输出文本，适合远程服务器调试（因为没有图形界面）。

---

### 2. 基本语法

```bash
tcpdump [选项] [过滤表达式]
```

> ⚠️ **注意**：通常需要 `sudo` 权限，因为抓包涉及底层网络接口。

---

### 3. 常用选项（Flags）

| 选项         | 含义      | 作用                                                         |
| :----------- | :-------- | :----------------------------------------------------------- |
| `-i`         | interface | 指定监听哪个网卡（如 `eth0`, `wg0`, `any`）。默认监听第一个非 loopback 接口。 |
| `-n`         | no DNS    | **不解析域名和端口名**。直接显示 IP 和端口号（如 `80` 而不是 `http`）。**强烈推荐加上**，速度快且清晰。 |
| `-nn`        | no name   | 连协议名称也不解析（如显示 `6` 而不是 `TCP`）。              |
| `-c`         | count     | 抓取指定数量的包后自动停止。例如 `-c 10` 抓10个就停。        |
| `-w`         | write     | 将抓到的包**保存为文件**（通常是 `.pcap` 格式），供 Wireshark 后续分析。 |
| `-r`         | read      | 读取之前保存的 `.pcap` 文件。                                |
| `-X`         | hex/ascii | 同时显示十六进制和 ASCII 码内容（适合看 HTTP 明文数据）。    |
| `-A`         | ASCII     | 只显示 ASCII 码内容（适合看网页源码、HTTP 头）。             |
| `-v` / `-vv` | verbose   | 显示更详细的信息（如 TTL, ID, 长度等）。                     |

---

### 4. 过滤表达式（Filter）—— 核心精华

`tcpdump` 的强大之处在于你可以像写 SQL 一样过滤数据包。

#### A. 基于主机 (Host)
```bash
# 抓取所有与 192.168.1.100 通信的包
tcpdump -i eth0 host 192.168.1.100

# 抓取源地址是 192.168.1.100 的包
tcpdump -i eth0 src host 192.168.1.100

# 抓取目标地址是 192.168.1.100 的包
tcpdump -i eth0 dst host 192.168.1.100
```

#### B. 基于端口 (Port)
```bash
# 抓取 HTTP 流量 (端口 80)
tcpdump -i eth0 port 80

# 抓取 SSH 流量 (端口 22)
tcpdump -i eth0 port 22

# 抓取源端口是 5000 的包
tcpdump -i eth0 src port 5000
```

#### C. 基于协议 (Protocol)
```bash
# 只抓取 TCP 包
tcpdump -i eth0 tcp

# 只抓取 UDP 包
tcpdump -i eth0 udp

# 只抓取 ICMP 包 (Ping)
tcpdump -i eth0 icmp
```

#### D. 组合逻辑 (and, or, not)
```bash
# 抓取来自 192.168.1.100 且目标是端口 80 的包
tcpdump -i eth0 src host 192.168.1.100 and dst port 80

# 抓取除了 SSH (22) 以外的所有流量
tcpdump -i eth0 not port 22

# 抓取 HTTP 或 HTTPS 流量
tcpdump -i eth0 port 80 or port 443
```

---

### 5. 实战场景示例

#### 场景 1：快速查看服务器有没有收到请求
```bash
sudo tcpdump -i any -nn port 80
```
*   `-i any`: 监听所有网卡。
*   `-nn`: 显示数字 IP 和端口，速度快。
*   **用途**：当你访问网站时，看终端是否有滚动，判断网络通不通。

#### 场景 2：调试 WireGuard VPN 连接
假设你的 WireGuard 接口是 `wg0`，你想看有没有数据包进出：
```bash
sudo tcpdump -i wg0 -nn -v
```
*   如果没有任何输出，说明隧道没建立成功，或者对端没发数据。
*   如果有输出，说明隧道是通的。

#### 场景 3：抓取 HTTP 明文内容（测试用）
```bash
sudo tcpdump -i eth0 -A -s 0 'port 80'
```
*   `-A`: 以 ASCII 显示内容。
*   `-s 0`: 抓取完整数据包（默认只抓前 68-96 字节，可能截断内容）。
*   `'port 80'`: 过滤 HTTP 流量。
*   **用途**：你可以直接在终端看到 HTTP Header 甚至 HTML 代码。

#### 场景 4：保存数据包供 Wireshark 分析
在服务器上抓包，下载到本地用 Wireshark 图形化分析：
```bash
# 在服务器上执行
sudo tcpdump -i eth0 -w capture.pcap port 443

# 按 Ctrl+C 停止后，将 capture.pcap 下载到本地
scp user@server:/path/capture.pcap .

# 在本地用 Wireshark 打开
wireshark capture.pcap
```

---

### 6. 输出结果解读

一个典型的 `tcpdump` 输出行：
```text
12:34:56.789012 IP 192.168.1.100.54321 > 10.0.0.1.80: Flags [S], seq 123456, win 65535, length 0
```

*   `12:34:56.789012`: 时间戳。
*   `IP`: 协议类型。
*   `192.168.1.100.54321`: **源 IP** . **源端口**。
*   `>`: 数据流向。
*   `10.0.0.1.80`: **目标 IP** . **目标端口**。
*   `Flags [S]`: TCP 标志位。
    *   `[S]`: SYN (连接请求)
    *   `[.]`: ACK (确认)
    *   `[P]`: PUSH (有数据)
    *   `[F]`: FIN (结束连接)
    *   `[R]`: RST (重置连接，通常表示连接被拒绝或中断)
*   `seq 123456`: 序列号。
*   `win 65535`: 窗口大小。
*   `length 0`: 数据载荷长度（0 表示只是握手包，没有实际数据）。

---

### 7. 常见陷阱与技巧

1.  **DNS 解析慢**：
    *   如果不加 `-n`，`tcpdump` 会尝试把 IP 反解成域名，把端口解成服务名（如 `ssh`）。这会导致输出延迟，甚至卡住。**永远记得加 `-n` 或 `-nn`**。

2.  **抓不到包？**
    *   检查网卡名字是否正确 (`ip addr` 查看)。
    *   检查防火墙是否丢弃了包（`tcpdump` 能看到被防火墙丢弃前的包，但如果包根本没到网卡，就抓不到）。
    *   如果是 WiFi，某些网卡不支持混杂模式。

3.  **性能影响**：
    *   在高流量服务器上全量抓包会消耗大量 CPU 和磁盘 I/O。**务必使用过滤表达式**，只抓你关心的流量。

4.  **WireGuard 特殊说明**：
    *   WireGuard 加密了数据包。如果你在物理网卡（如 `eth0`）上抓包，看到的是加密的 UDP 包。
    *   如果你想看解密后的内容（比如里面的 TCP/HTTP），必须在 **WireGuard 虚拟接口**（如 `wg0`）上抓包：
        ```bash
        sudo tcpdump -i wg0 -nn
        ```

### 总结
*   **简单看连通性**：`tcpdump -i any -nn host <IP>`
*   **看具体服务**：`tcpdump -i eth0 -nn port <Port>`
*   **保存分析**：`tcpdump -i eth0 -w file.pcap`
*   **看明文内容**：`tcpdump -i eth0 -A -s 0 port 80`

掌握 `tcpdump` 是成为高级 Linux 用户和网络工程师的必经之路。