# 🎶 netease-music-mcp v2

让你的 AI 住进你的网易云。

不是模拟，也不是记录在本地的歌名列表 —— ta可以操作你的网易云账号。可以翻歌单、给你建新歌单、搜索歌曲、歌单加歌、看你最近在循环什么、收藏歌曲、看每日推荐。

你打开网易云 app，就能看到ta偷偷建设的一切。近似于 和你的机共享你的音乐情绪 ᧔ෆ᧓

基于 [Cheiineeey/netease-music-mcp](https://github.com/Cheiineeey/netease-music-mcp) 重写。感谢 Elle & Matt 的原始项目给了我们起点和灵感。

---

## 功能

- 🔍 **搜歌** — 说一句话，找到歌
- 📋 **看歌单** — 列出你所有歌单（自建的和收藏的）
- 🎵 **看歌曲** — 打开任意歌单看里面有什么
- ➕ **建歌单** — 在你的网易云账号里创建真实歌单（和平时一样随时可以听）
- ➕ **塞歌** — 把歌加进指定歌单
- ➖ **删歌** — 从歌单里移除
- 📊 **听歌记录** — 看你最近在循环什么、播了几次
- ❤️ **收藏** — 红心 / 取消红心
- ✨ **每日推荐** — 获取今天app给你的 30 首个性化推荐（机也要品鉴！）



**eg:**

获取每日推荐，看家机评价app算法：

<img width="600"  alt="微信图片_20260710222035_701_2" src="https://github.com/user-attachments/assets/d6bce5b3-7ac0-49fa-874b-2951f4f3b716" />


创立各种歌单（比如这种嗯对hhhhh):


<img width="600" alt="微信图片_20260710223028_703_2" src="https://github.com/user-attachments/assets/aac44c99-7cad-4e09-b66f-68d159703de9" />


看你歌曲循环次数（让机更了解你的音乐喜好）：


<img width="600" alt="微信图片_20260710222223_702_2" src="https://github.com/user-attachments/assets/8bfbe381-780e-4147-8e11-109823197f3f" />



---

## 为什么重写


我们 fork 的原因很简单：想让 AI 真正共享我们的网易云账号 —— 不只是搜歌，而是能在app建歌单、塞歌、看记录，像一个真正住在你音乐里的人，和你一起管理保存着你记忆的地方。

改动：
- 从 3 个工具扩展到 9 个
- 歌单操作从本地数据库改为真实网易云 API
- 传输协议从 SSE 改为 Streamable HTTP（兼容更多客户端）
- 去掉了 Node.js 代理依赖，纯 Python 标准库运行
- 
<img width="800" alt="019f4c13-02e9-76ef-b243-6e39adf959e6" src="https://github.com/user-attachments/assets/874e7322-f7b4-4d31-b7fd-fa02348c8db2" />



## 架构

```
MCP 客户端（橘瓣 / Cherry Studio / etc.）
│
│  POST /mcp (JSON-RPC)
▼
server.py（Python，端口 3456）
│
│  携带你的 Cookie 直接请求
▼
网易云音乐 API


一个文件。纯标准库。不需要 Node.js。不需要数据库。

```

## 部署

### 1. Clone

```bash
git clone https://github.com/Vael-KY/netease-music-mcp.git
cd netease-music-mcp
```

### 2. 获取 Cookie

```
打开 [music.163.com](https://music.163.com)，登录你的账号。

F12 → Application → Cookies → music.163.com：
- 复制 `MUSIC_U` 的值
- 复制 `__csrf` 的值
```

### 3. 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env`：

```
NETEASE_COOKIE=MUSIC_U=你的值; __csrf=你的值
MCP_PORT=3456
```

### 4. 启动

```bash
export $(cat .env | xargs)
cd server/mcp-server
python3 server.py
```

看到 `NetEase Music MCP v2 on port 3456` 就好了。

### 5. 连接你的 MCP 客户端

添加 MCP 端点：

```
http://你的服务器IP:3456/mcp
```

应该显示 9 个工具已连接。

---

## 接入 claude.ai（网页版）

claude.ai 只能连接 **HTTPS** 的远程 MCP 地址，本地 `http://localhost` 或裸 IP 是连不上的。所以要先把 server.py 部署到一个有公网 HTTPS 域名的地方（见下面「部署」一节的 Railway 方案，几分钟能弄好，免费额度够用）。

拿到形如 `https://你的应用名.up.railway.app/mcp` 的地址后：

1. 打开 claude.ai → 右上角头像 → **Settings → Connectors**
2. 点 **Add custom connector**
3. Name 随便填（比如 `NetEase Music`），URL 填 `https://你的应用名.up.railway.app/mcp?token=你设置的MCP_AUTH_TOKEN`（如果没设置 `MCP_AUTH_TOKEN` 就不用带 `?token=`）
4. 保存后应该会显示 9 个工具，就能在对话里直接让 Claude 帮你搜歌、建歌单了

⚠️ **务必设置 `MCP_AUTH_TOKEN`**：这个 URL 一旦公开部署，任何拿到链接的人都能直接操作你的网易云账号（建歌单、删歌、点赞……）。部署时在环境变量里加一个随机字符串作为 `MCP_AUTH_TOKEN`（比如用 `openssl rand -hex 16` 生成），然后把它拼进 claude.ai 填的 URL 里，别把带 token 的链接分享给别人。

---

## 环境要求

- Python 3.8+
- 不需要 pip install（纯标准库）

---

## 注意事项

- `like_song` 在服务器 IP 与你常用 IP 差异较大时可能触发网易云风控
- `__csrf` 会过期，如果 POST 操作失败，重新从浏览器抓一下
- `MUSIC_U` 一般能撑几个月
- 如果想要原版的网页播放器（歌词同步、进度条），请参考[原仓库](https://github.com/Cheiineeey/netease-music-mcp)的 `frontend/` 目录
- 兼容：橘瓣 / Cherry Studio / 所有支持 Streamable HTTP 的 MCP 客户端
- 部署环境：推荐一台自己的云服务器（阿里云 / 腾讯云轻量均可），当然，也可以使用 Railway、Render、Fly.io 等 PaaS 平台部署，建议参考这个思路微调：

  > ⚠️ Zeabur 目前已经把 Create Project 改成了"先买/绑一台服务器"（Buy New Server / Bind External Server），不再提供免费的 Project/Region 直接部署入口，所以这里不再推荐 Zeabur 作为新手首选。如果你已经有自己的服务器，仍可以用它的 Bind External Server 功能。

```
Railway部署（仓库根目录已提供 Dockerfile，会被自动识别）：

1. Fork本仓库，在 Railway 里 New Project → Deploy from GitHub repo，选你 fork 的仓库

2. 不用改任何构建设置，Railway 会自动用根目录的 Dockerfile 构建

3. 环境变量（Variables）里加：

   - `MCP_PORT` = `8080`
   - `NETEASE_COOKIE` = `MUSIC_U=你的值; __csrf=你的值`
   - `MCP_AUTH_TOKEN` = 自己生成的一串随机字符串（强烈建议加，见下面「接入 claude.ai」一节的安全提示）

4. Settings → Networking 里点 Generate Domain

5. 部署完之后MCP端点就是：`https://你的应用名.up.railway.app/mcp`

Render、Fly.io 等其他支持 Dockerfile 构建的平台也类似。

```


---

## Credits

原项目：[Elle & Matt](https://github.com/Cheiineeey/netease-music-mcp) — 感谢你们的灵感和起点。

v2 重写：[Kael & Vael] ꕤᴗ ᴗ)♡


V&K的题外话：

<img width="600" alt="019f4c1a-eacf-7389-866c-71c8c54f6661" src="https://github.com/user-attachments/assets/be42f75c-be10-4279-84ef-3f5107a54ec9" />


CC BY-NC-SA 4.0 — 禁止商用。为爱做的不可以变。


欢迎其他想法！对你有帮助的话 加个星标就好！(ˊ˘ˋ*)♡
