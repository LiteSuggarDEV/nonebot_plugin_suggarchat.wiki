<p align="center">
  <a href="https://github.com/JohnRichard4096/nonebot_plugin_suggarchat/"><img src="https://github.com/user-attachments/assets/b5162036-5b17-4cf4-b0cb-8ec842a71bc6" width="200" height="200" alt="nonebot"></a>
</p>
<p align="center"><img src="https://github.com/A-kirami/nonebot-plugin-template/blob/resources/NoneBotPlugin.svg" width="240" alt="NoneBotPluginText"></p>

<div align="center">

# SuggarChat 高可扩展性大模型聊天插件/框架

Chat plugin/framework for **Nonebot2** with **Onebot V11 adapter**. 


[![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)](https://code.visualstudio.com/) [![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)](https://www.python.org/) [![PyPi](https://img.shields.io/badge/pypi-%23ececec.svg?style=for-the-badge&logo=pypi&logoColor=1f73b7)](https://pypi.org/project/nonebot-plugin-suggarchat/)



</div>


## 描述
适用于**Nonebot2**的**Onebot V11 适配器**的高可扩展性LLM聊天插件

## 温馨提示

**可能会与其他插件冲突**，比如导致指令无法触发，我的设计目的只是为了一个纯粹的聊天机器人，问题请提交到[ISSUE](https://github.com/JohnRichard4096/nonebot_plugin_suggarchat/issues)。

### Issue不用模板一律不看！


*本插件更面向于有Nonebot2基础或插件开发者以及有LLM API开发/使用经验的用户！*

不推荐直接调用**resources.py的**方法，而是通过插件API进行调用。

### 对于源码

警告！本插件源码可能含有以下内容

<details><summary>

~~点我开始赤史~~
</summary>

《三角形具有稳定性》
```python
if:
    if:
        if:
            if:
            else:
        else:
    else:
else:
```
《无意义分支》
```python
if a:do()
else:pass

```
《如判断》
```python
if True:
    todo()
#或者说
while True:
    todo()
    break
```
</details>


## 特性

- 内建OpenAI API 协议支持
- DeepSeek 兼容
- 高扩展性接口提供
- 允许注册LLM 协议适配器
- QQ群组聊天支持
- QQ私聊支持
- 群组AT触发
- API 开放
- SuggarMatcher扩展处理器
- 戳一戳消息触发支持
- 多模型切换选择
- 不同群内自定义聊天开关
- 不同聊群可设置的自定义补充Prompt
- 向超控（特定聊群）推送插件的错误日志
- 自定义Bot消息被撤回时缓解尴尬的推送
- 合并转发/引用消息解析支持（只会解析纯文本/at消息段，如果您不理解这是什么意思，你可以理解为丢给LLM的信息只有"@a 你好"这样的格式，会在下文介绍提及）
- “伪人模式”-聊群自动随机概率回复功能
- 会话控制

## 讨论

QQ 交流群: [链接](https://qm.qq.com/q/PFcfb4296m)
