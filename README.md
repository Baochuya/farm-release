# QQ农场助手 · 分发包（不含源码）

**两种形态：**
- 🐮 **飞牛OS 原生应用**（推荐）：`.fpk` 一键安装，应用中心托管启停，数据在 `/vol1/@appdata/qq-farm-bot/data`
- 📱 **安卓 App**：`v*` 标签下的 APK，登录页填你自己的后端地址

一个后台同时挂 **QQ农场 + QQ餐厅 + 羊了个羊**，多账号独立进程，Web 面板管理。

---

## 一、飞牛OS（fnOS）安装

1. 打开 [Releases](../../releases)，找到 **`fnos-v*`** 最新一条
2. 下载 `qq-farm-bot-fnos-v<版本>.fpk`
3. 飞牛OS → **应用中心 → 手动安装** → 选这个文件
4. 装完点「打开」，或浏览器访问 `http://<NAS-IP>:3007`
5. 默认 `admin` / `admin`，**首次登录立刻改密码**

### 数据目录（升级/重装/卸载都保留）

```
/vol1/@appdata/qq-farm-bot/
  data/       账号、配置、日志（accounts.json / users.json / mengka.json ...）
  runtime/    unix socket + 进程锁
  *.log
```

### 更新

**统一走应用中心**：安装新版 `.fpk`，数据目录 `/vol1/@appdata/qq-farm-bot/data` 不动。

> Web 面板「系统更新」在原生应用下会提示「请通过应用中心更新」——不做网页内自替换。

### 包内含

| 文件 | 作用 |
|---|---|
| `bin/qq-farm-bot` | 后端（面板 + 业务 + 调度） |
| `bin/qq-farm-session-host` | 游戏连接宿主（常驻，更新不断连） |
| `bin/petserver` | 宠物服务（本机回环 8097） |
| `cmd/*` | install_init / start / stop / status / uninstall_init / upgrade_init |
| `ui/config` | 应用中心入口 |

---

## 二、安卓 App

1. 找 **`v*`** 标签最新一条（如 `v0.1.79`），下载 `farm-mobile-*-release.apk`
2. 安装后打开，登录页 **「服务器地址」** 填你后端地址：
   - 同机：`http://127.0.0.1:3007`
   - 局域网：`http://192.168.x.x:3007`
   - 公网：`https://你的域名`
3. 注册（QQ 邮箱收验证码）→ 登录 → 连你自己的后端

---

## 三、标签规则

| 标签 | 内容 |
|---|---|
| `fnos-v*` | 飞牛OS 原生应用包（`.fpk`）+ 后端增量包 + 校验值 |
| `v*` | 安卓 App APK |

> 旧的 `server-v*` 二进制发布已下线，统一改为飞牛原生应用形态。

---

## 四、校验

每个 release 都有 `sha256sums.txt`：

```bash
sha256sum -c sha256sums.txt
```
