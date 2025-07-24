<div align="center">
  <a href="https://github.com/JohnRichard4096/nonebot_plugin_suggarchat/">
    <img src="https://github.com/user-attachments/assets/b5162036-5b17-4cf4-b0cb-8ec842a71bc6" width="200" alt="SuggarChat Logo">
  </a>
  <h1>SuggarChat</h1>
  <h3>高扩展性大模型聊天框架</h3>

[![PyPI Version](https://img.shields.io/pypi/v/nonebot-plugin-suggarchat?color=blue&style=flat-square)](https://pypi.org/project/nonebot-plugin-suggarchat/)
[![Python Version](https://img.shields.io/badge/python-3.9+-blue?logo=python&style=flat-square)](https://www.python.org/)
[![NoneBot Version](https://img.shields.io/badge/nonebot2-2.0.0rc4+-blue?style=flat-square)](https://nonebot.dev/)
[![License](https://img.shields.io/github/license/JohnRichard4096/nonebot_plugin_suggarchat?style=flat-square)](LICENSE)
[![QQ Group](https://img.shields.io/badge/QQ%E7%BE%A4-1002495699-blue?style=flat-square)](https://qm.qq.com/q/PFcfb4296m)

</div>

> :warning: 本文档为SuggarChat **V3** (V3.x) 编写，我们不再提供1.x,2.x的任何额外支持

## ✨ 核心特性

### 🚀 核心功能
- 开箱即用的 OpenAI/DeepSeek/Gemini...... 协议支持
- 可独立运行的基本聊天机器人
- 支持群聊/私聊双模式
- AT触发与智能上下文管理
- 戳一戳消息交互支持
- 多模型热切换能力
- 多角色热切换能力
- 多模态模型支持

### 🧩 扩展体系
- 模块化协议适配器架构
- 开放插件API接口
- SuggarMatcher扩展处理器
- 自定义消息解析引擎

### 🛠️ 高级能力
- 伪人模式（随机概率自动回复）
- 消息撤回缓解机制
- 异常日志推送至管理群
- 会话生命周期控制
- Token智能管理策略

## ⚠️ 使用须知

1. **兼容性说明**  
   本插件主要面向 Onebot V11 协议，与其他插件可能存在指令冲突

2. **目标用户**  
   ▶️ 适合具有以下经验的开发者：  
   - Nonebot2 基础开发能力  
   - 大模型API调用经验  
   - 插件扩展开发需求

3. **开发规范**  
   ▶️ 建议通过标准API进行交互  
   ▶️ 不推荐直接调用底层资源模块

## 🔧 技术支持

### 问题反馈
- 请严格使用 [ISSUE 模板](https://github.com/JohnRichard4096/nonebot_plugin_suggarchat/issues)
- 非规范问题报告将不予受理

### 代码趣闻
<details>
<summary>开发者的小幽默</summary>

```python
# 经典俄罗斯套娃式判断
if condition1:
    if condition2:
        if condition3:
            # 核心逻辑
        else:
            # 异常处理
    else:
        # 备用方案
else:
    # 保底策略
```
```python
# 薛定谔的条件分支
if True:
    execute_critical_code()
else:
    # 理论上永不执行
    launch_missile()  # 请放心，这里永远不会运行
```

</details>