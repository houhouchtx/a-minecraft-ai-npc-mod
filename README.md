# AI NPC (DeepSeek) 使用说明

模组版本：**1.0.0**  
文件位置：`mods/ai_npc.jar`

---

## 可用版本（重要）

本模组**仅适用于**下列组合，其它版本无法使用：

| 项目 | 要求 |
|------|------|
| Minecraft | **26.2**（`~26.2`，即 26.2.x） |
| Java | **25 或更高** |
| Fabric Loader | **0.19.3 或更高** |
| Fabric API | 需要安装（与 26.2 对应版本） |
| Carpet | **必须安装**（用于生成带皮肤的假人 NPC） |

说明：

- 这是**纯服务端模组**，玩家原版客户端即可进入，**不需要**在客户端再装一份。
- **不能**用于 1.20 / 1.21 等旧版本，也不能用于 Forge / NeoForge。
- 服务端必须已装好 Carpet，否则带自定义皮肤的 NPC 无法生成。

---

## 安装

1. 确认服务端是 Fabric + Minecraft 26.2，且已安装：
   - Fabric API
   - Carpet
2. 把 `ai_npc.jar` 放进服务端的 `mods` 文件夹。
3. 启动服务端一次，会自动生成配置文件：
   - `config/ai_npc.json` —— NPC 设定（名字、人设、皮肤、API Key）
   - `config/ai_npc_spawns.json` —— 已生成 NPC 的位置存档（一般不用手改）

---

## 快速上手

1. 用记事本打开 `config/ai_npc.json`。
2. 填入 DeepSeek API Key（到 https://platform.deepseek.com/ 获取）：
   ```json
   "apiKey": "sk-你的密钥"
   ```
3. 保存后进游戏执行：
   ```
   /ainpc reload
   /ainpc list
   /ainpc spawn guide
   ```
4. **右键** NPC 开始对话；聊天输入内容会发给该 NPC。
5. 说「再见」「拜拜」「bye」等可结束对话，或用 `/ainpc stop`。

---

## 游戏内命令

| 命令 | 作用 |
|------|------|
| `/ainpc spawn <id>` | 在脚下生成指定 NPC（如 `guide`、`merchant`、`gruff`） |
| `/ainpc despawn <id>` | 移除指定 NPC |
| `/ainpc list` | 列出全部 NPC（是否已生成、是否有自定义皮肤） |
| `/ainpc talk` | 与附近 6 格内最近的 NPC 对话 |
| `/ainpc reload` | 重新加载 `ai_npc.json` |
| `/ainpc stop` | 结束你当前与 AI 的对话 |

注意：`spawn` 参数必须用配置里的**英文 id**（如 `gruff`），不能直接用中文名字「恶棍」。

---

## 配置说明（`config/ai_npc.json`）

### 全局设置

| 字段 | 含义 |
|------|------|
| `apiKey` | DeepSeek API Key（必填才能调用 AI；不填仍有少量本地内置对话） |
| `baseUrl` | API 地址，默认 `https://api.deepseek.com` |
| `model` | 模型名，常用 `deepseek-chat` 或 `deepseek-reasoner` |
| `maxHistoryMessages` | 发给 AI 的历史轮数上限 |
| `requestTimeoutSeconds` | 请求超时秒数 |
| `temperature` | 回复随机度 |
| `endConversationWords` | 说出这些词会结束对话 |

### 每个 NPC（`npcs` 下的条目）

```json
"gruff": {
  "name": "恶棍",
  "greeting": "开场白……",
  "systemPrompt": "这个 NPC 的 AI 人设 / 提示词",
  "skinValue": "",
  "skinSignature": ""
}
```

| 字段 | 含义 |
|------|------|
| 键名（如 `gruff`） | `/ainpc spawn` 用的 **id** |
| `name` | 头顶显示名（建议不超过 **16** 个字符） |
| `greeting` | 右键开始对话时的第一句话 |
| `systemPrompt` | 该 NPC 独有的 AI 提示词（人设） |
| `skinValue` / `skinSignature` | 自定义皮肤材质串；留空则用默认 Steve 皮肤 |

每个 NPC 有**独立名字、独立提示词、独立对话历史、可选独立皮肤**。

---

## 如何给 NPC 换皮肤

1. 打开 https://mineskin.org ，上传皮肤 PNG。
2. 复制生成的：
   - `value` → 填到 `skinValue`
   - `signature` → 填到 `skinSignature`
3. 保存配置后：
   ```
   /ainpc reload
   /ainpc spawn gruff
   ```
   （修改皮肤/名字后需要重新 spawn 才会生效）

原版客户端只认 Mojang 签名的材质，所以不能直接把 PNG 丢到服务端；必须走 mineskin 这类材质串方式。

---

## 如何新增一个 NPC

在 `npcs` 里再加一段（注意：上一行对象结尾的 `}` 后面要有**逗号**）：

```json
"guard": {
  "name": "守卫",
  "greeting": "站住！这里是禁地。",
  "systemPrompt": "You are a stern guard NPC. Keep replies short. Reply in the same language the player uses.",
  "skinValue": "",
  "skinSignature": ""
}
```

然后：

```
/ainpc reload
/ainpc spawn guard
```

JSON 写错（例如漏逗号）会导致整份配置读失败。可用 https://jsonlint.com 先校验再保存。

---

## 关于 `ai_npc_spawns.json`

这个文件记录「哪些 NPC 已生成、在什么坐标」。  
服务器重启后，模组会按它自动把假人 NPC 重建回来，一般**不需要手动编辑**。

---

## 对话说明

- **右键 NPC**：开始 / 结束对话。
- **聊天消息**：对话中时会被模组截获，只发给该 NPC，不会当普通公屏聊天发出。
- **内置对话**：部分常见关键词会走本地回复，不耗费 API。
- **DeepSeek**：未命中内置对话且已配置 API Key 时，才会请求 AI。

---

## 常见问题

**Q：客户端要不要装模组？**  
A：不用。这是服务端模组。

**Q：`/ainpc spawn gruff` 报错？**  
A：确认已装 Carpet；确认配置 JSON 合法；确认用的是英文 id；看服务端日志或屏幕上的错误提示。

**Q：NPC 重启后消失？**  
A：假人本身不存盘，模组靠 `ai_npc_spawns.json` 自动重建。若启动时报配置错误，重建可能跳过。

**Q：改人设 / 皮肤不生效？**  
A：先 `/ainpc reload`，再对该 id 重新 `/ainpc spawn <id>`。

**Q：能用 1.21 / 1.20 吗？**  
A：不能。当前仅支持 **Minecraft 26.2 + Java 25 + Fabric + Carpet**。

---

## 安全提醒

- 不要把 `apiKey` 发给别人，也不要提交到公开网盘 / GitHub。
- 若密钥曾泄露，请到 DeepSeek 控制台作废并换新密钥。