# 农场三合一自动化 · 分发包（源码不公开）

一个后台同时挂 **QQ农场 + QQ餐厅 + 羊了个羊**，多账号独立进程。本仓库只放**编译好的产物**，不含源码。

---

## 这是啥？怎么用？

- **后端（服务端）** = 下面的二进制压缩包，下载解压直接跑，会开一个 Web 面板
- **App（安卓）** = APK，装手机上，登录页填你后端的地址即可

不是"只有 App"——后端就在 Releases 里，往下看。

---

## 一、部署后端（最简单：二进制）

1. 打开 [Releases](../../releases)，找到标签以 **`server-v`** 开头的最新一条
2. 按你的系统下载**一个**压缩包：
   - Linux：`qq-farm-bot-linux-x64.tar.gz`
   - Windows：`qq-farm-bot-win-x64.zip`
3. 解压，得到 `qq-farm-bot`（Win 是 `qq-farm-bot.exe`）+ `qq-farm-session-host` + `updater.mjs`
4. 运行：
   - **Linux**：`./qq-farm-bot`
   - **Windows**：双击 `qq-farm-bot.exe`
5. 浏览器打开 `http://localhost:3007`（默认账号 `admin` / `admin`，登录后立刻改密码）

> 后端会自动拉起独立的游戏连接进程（session-host），更新/重启后端时挂机不断连。

### 在线更新

```bash
node updater.mjs version     # 查版本
node updater.mjs update      # 一键更新（自动走加速源，游戏不断连）
```

或者直接在后端 Web 面板 → 设置 → 系统更新 → **检测更新 / 一键更新**。

### Docker 部署

需要源码（在私库），本公开仓库不提供 Docker 镜像源码。用二进制部署即可，效果一样。

---

## 二、装 App 并连你的后端

1. 找标签以 **`v`** 开头的最新一条（如 `v0.1.72`），下载 `farm-mobile-*-release.apk`
2. 手机安装
3. 打开 App → 登录页会看到 **「服务器地址」** 输入框 → 填你后端的地址，例如：
   - 同一台电脑：`http://127.0.0.1:3007`
   - 局域网手机：`http://192.168.x.x:3007`
   - 公网：`https://你的域名`
4. 注册账号（用户名可随意，邮箱需 QQ 邮箱收验证码），登录即连你的后端

---

## 发布标签规则

| 标签前缀 | 内容 |
|---|---|
| `server-v*` | 服务端二进制（Win/Linux 压缩包 + 校验值） |
| `v*` | 安卓 App APK |

---

## 校验

每个 release 都有 `sha256sums.txt`，下载后可校验文件完整性：

```bash
sha256sum -c sha256sums.txt
```
