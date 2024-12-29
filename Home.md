### Nonebot Plugin Suggarchat Wiki

#### 一、安装方式

1. **通过pip安装**
   - 确保已安装Python（版本>=3.9）。
   - 打开命令行工具，执行以下命令来安装插件：
     ```bash
     pip install nonebot-plugin-suggarchat
     ```

2. **从源码安装**
   - 克隆仓库到本地：
     ```bash
     git clone https://github.com/JohnRichard4096/nonebot_plugin_suggarchat.git
     ```
   - 进入项目目录并安装依赖：
     ```bash
     cd nonebot_plugin_suggarchat
     pip install -r requirements.txt
     ```

#### 二、配置文件

- **配置文件路径**：通常位于项目的根目录下，文件名为`config.yaml`。
- **配置项说明**：

| 配置项 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `open_ai_base_url` | string | 必填 | OpenAI API的基础URL |
| `open_ai_api_key` | string | 必填 | OpenAI API的密钥 |
| `admin_group` | int | 0 | 管理员群聊ID，用于接收错误日志等通知 |
| `admins` | list[int] | [] | 管理员QQ号列表 |
| `enable` | bool | True | 是否启用插件 |
| `allow_custom_prompt` | bool | False | 是否允许自定义Prompt |
| `send_msg_after_be_invited` | bool | True | 当机器人被邀请加入新群时是否发送欢迎消息 |
| `group_added_msg` | string | "欢迎使用Suggar聊天插件！" | 加入新群后的欢迎消息 |
| `memory_lenth_limit` | int | 50 | 记忆长度限制 |

#### 三、指令介绍

1. **聊天菜单**
   - **命令**：`/聊天菜单` 或 `/chat_menu`
   - **描述**：展示聊天功能菜单，包含各种命令及其描述。

2. **删除记忆**
   - **命令**：`/del_memory` 或 `/失忆` 或 `/删除记忆` 或 `/删除历史消息` 或 `/删除回忆`
   - **描述**：清除当前群聊或私聊的记忆数据。

3. **启用聊天**
   - **命令**：`/enable_chat` 或 `/启用聊天`
   - **描述**：在当前群聊中启用聊天功能。

4. **禁用聊天**
   - **命令**：`/disable_chat` 或 `/禁用聊天`
   - **描述**：在当前群聊中禁用聊天功能。

5. **设置Prompt**
   - **命令**：`/prompt <arg>`
   - **描述**：管理自定义Prompt。支持子命令：
     - `--(show)`：展示当前提示词。
     - `--(clear)`：清空当前Prompt。
     - `--(set) [文字]`：设置新的提示词。

6. **调试模式开关**
   - **命令**：`/debug`
   - **描述**：开启或关闭调试模式，适用于开发者。

7. **处理戳一戳事件**
   - **触发条件**：当用户戳一戳机器人时触发。
   - **描述**：根据配置发送预定义的消息。

8. **消息撤回处理**
   - **触发条件**：当有消息被撤回时触发。
   - **描述**：根据配置发送缓解尴尬的消息。

#### 四、特性

- **OpenAI API 支持**
- **QQ群组聊天支持**
- **QQ私聊支持**
- **群组AT触发**
- **API 开放**
- **戳一戳消息触发支持**
- **多模型切换选择（未来支持）**
- **黑名单/白名单（未来支持）**
- **不同群内自定义聊天开关**
- **不同聊群可设置的自定义补充Prompt**
- **向超控（特定聊群）推送插件的错误日志**
- **自定义Bot消息被撤回时缓解尴尬的推送**
- **合并转发/引用消息解析支持（只会解析纯文本/at消息段）**

#### 五、讨论

- **QQ 交流群**: [链接](https://qm.qq.com/q/PFcfb4296m)