# OpenClaw Simple WebChat

一个基于 OpenClaw Gateway WebSocket API 的简洁聊天前端。

## 特点

- ✅ 单文件 HTML，无需构建
- ✅ 支持 WebSocket 实时通信
- ✅ 流式消息显示
- ✅ 简单的 Markdown 渲染
- ✅ 本地存储配置
- ✅ 支持停止生成

## 使用方法

### 1. 启动 Gateway

```bash
openclaw gateway --port 18789
```

### 2. 获取 Gateway Token

查看你的配置文件 `~/.openclaw/openclaw.json`：

```json
{
  "gateway": {
    "auth": {
      "mode": "token",
      "token": "your-gateway-token"
    }
  }
}
```

或者生成一个新 token：

```bash
openssl rand -hex 32
```

### 3. 打开 WebChat

直接用浏览器打开 `index.html` 文件，或者用简单的 HTTP 服务器：

```bash
# 使用 Python
cd ~/.openclaw/workspace/webchat
python3 -m http.server 8080

# 然后访问 http://localhost:8080
```

### 4. 配置连接

在页面中配置：
- **WebSocket URL**: `ws://localhost:18789` (本地) 或远程地址
- **Auth Token**: 你的 Gateway token
- **Session Key**: `main` (默认主会话) 或其他会话键

点击 **连接** 即可开始聊天！

## Gateway 配置

### 本地访问（最简单）

```json5
{
  gateway: {
    port: 18789,
    bind: "loopback",
    auth: {
      mode: "token",
      token: "your-secret-token"
    }
  }
}
```

### 远程访问（Tailscale）

```bash
openclaw gateway --tailscale serve
```

然后访问：`https://<your-magicdns>/`

### 远程访问（直接绑定）

```json5
{
  gateway: {
    port: 18789,
    bind: "0.0.0.0",
    auth: {
      mode: "token",
      token: "your-secret-token"
    }
  }
}
```

⚠️ 注意：直接暴露到公网需要额外的安全措施！

## WebSocket API

这个 WebChat 使用了以下 Gateway WebSocket 方法：

| 方法 | 说明 |
|------|------|
| `connect` | 建立连接并认证 |
| `chat.history` | 获取历史消息 |
| `chat.send` | 发送消息 |
| `chat.abort` | 停止生成 |
| `chat.inject` | 注入消息（仅 UI） |

### 示例请求

```javascript
// 连接认证
ws.send(JSON.stringify({
  method: 'connect',
  params: {
    auth: { token: 'your-token' }
  }
}));

// 获取历史
ws.send(JSON.stringify({
  method: 'chat.history',
  params: {
    sessionKey: 'main',
    limit: 50
  }
}));

// 发送消息
ws.send(JSON.stringify({
  method: 'chat.send',
  params: {
    sessionKey: 'main',
    text: '你好！',
    idempotencyKey: 'msg-123456'
  }
}));

// 停止生成
ws.send(JSON.stringify({
  method: 'chat.abort',
  params: {
    sessionKey: 'main',
    runId: 'run-abc123'
  }
}));
```

## 设备配对

首次从新浏览器/设备连接时，可能需要设备配对：

```bash
# 查看待批准的设备
openclaw devices list

# 批准设备
openclaw devices approve <requestId>
```

本地连接 (`127.0.0.1`) 通常自动批准。

## 自定义

### 修改样式

编辑 `index.html` 中的 `<style>` 部分。

### 添加功能

可以参考 OpenClaw Control UI 的源码：
- 位置：`/opt/homebrew/lib/node_modules/openclaw/dist/control-ui/`
- 文档：`/opt/homebrew/lib/node_modules/openclaw/docs/web/control-ui.md`

## 安全注意事项

1. **不要将 token 泄露给他人**
2. 远程访问时务必使用强 token
3. 考虑使用 Tailscale 等安全隧道
4. 生产环境建议添加额外的认证层

## 与 Control UI 的区别

| 功能 | Simple WebChat | Control UI |
|------|---------------|------------|
| 聊天 | ✅ | ✅ |
| 配置管理 | ❌ | ✅ |
| Cron 任务 | ❌ | ✅ |
| 技能管理 | ❌ | ✅ |
| 日志查看 | ❌ | ✅ |
| 文件大小 | ~14KB | ~5MB+ |
| 复杂度 | 低 | 高 |

Simple WebChat 专注于**纯聊天**，没有管理功能，更适合分享给他人使用。

## 相关资源

- [OpenClaw 文档](https://docs.openclaw.ai)
- [Gateway WebSocket API](/opt/homebrew/lib/node_modules/openclaw/docs/concepts/typebox.md)
- [Control UI 文档](/opt/homebrew/lib/node_modules/openclaw/docs/web/control-ui.md)
