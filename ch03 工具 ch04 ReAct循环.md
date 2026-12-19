## 1. 工具调用流程
### 1.1 流程步骤
1. 注册工具  
使用agent的Toolkit进行工具的注册  
注意工具的注释需要精确描述工具的功能以及何时调用，在注释中描述工具的参数和返回结果
>  agentScope拥有内置工具
>>使用内置工具也需要手动的在ToolKit中注册上

| 工具 | 作用 | 只读 |
|---|---|---|
| `Bash` | 执行 shell 命令 | 否 |
| `PowerShell` | Windows 上执行 PowerShell | 否 |
| `Read` | 按行号读取文件，返回带行号的文本 | 是 |
| `Write` | 创建或覆盖文件 | 否 |
| `Edit` | 在文件中做精确字符串替换 | 否 |
| `Glob` | 按文件名模式查找 | 是 |
| `Grep` | 按内容搜索（基于 ripgrep） | 是 |
| `TaskCreate` / `TaskList` / `TaskUpdate` | 维护任务清单 | 否（三个都是） |
| `AskUser` | 向用户提出选择题（2.0.9 起可用） | 是 |


2. agent携带toolKit的json schema上下文调调用大模型
json schema的示例如下：
```json
[
  {
    "type": "function",
    "function": {
      "name": "count_text",
      "description": "统计一段文本的字符数、中文字数与行数。",
      "parameters": {
        "properties": {
          "text": {
            "description": "需要统计的文本内容。",
            "type": "string"
          }
        },
        "required": [
          "text"
        ],
        "type": "object"
      }
    }
  }
]
```
3. 模型回复格式化的内容，描述需要调用的工具，以及给工具的参数
4. agent解析大模型给的工具调用信息，调用工具并获取结果
5. agent携带工具调用结果再次调用大模型
6. 大模型根据调用结果组装最终回答返回
7. agent输出最终回答给用户
### 1.2. 工具调用报错怎么办？
> 工具调用报错分几种情况:
> 1. 解析模型返回的请求参数报错  
> 3. 找不到工具名（需要告诉大模型找不到这个名字的工具，把提供给大模型正确的工具名列表）
> 2. 工具执行时报错  
>   
> 这几种情况都要包在异常处理中，作为调用工具的报错返回给大模型

工具调用报错，agent会把报错信息作为工具结果回传给大模型  
大模型看到结果就知道了执行报错，他会尝试解决工具调用报错，返回新的工具调用信息  
agent收到大模型新的工具调用信息，继续调用工具获取结果然后发给大模型
持续以上循环，直到工具调用成功，返回最终结果
> 此处应该有一个重试次数的兜底机制，防止工具调用一直报错，卡在这个循环里

## 2. React循环
### 2.1.  循环什么时候停？
* 没有需要调用的工具了
* 达到设定的最大循环次数了(max_itr）
* 用户中断——在最后一次模型输出后不再进行后续循环
* 抛异常、进程直接崩溃

> agent预设的几种finish reason  
> <font color="red">
> * 里面有length，为什么说MODEL_CALL_END事件只有COMPLETED和INTERRUPTED两个完成原因，那这个length是怎么来的？  
> * 模型中断原因和agent中断原因的对应关系？
> </font>
```python
class ReplyFinishedReason(StrEnum):
    """The reason a reply finished."""

    COMPLETED = "completed" # 正常结束
    LENGTH = "length" # 达到最大token长度
    INTERRUPTED = "interrupted" # 用户中断？
    EXCEED_MAX_ITERS = "exceed_max_iters" # 达到最大循环次数
    ERROR = "error" # 报错？
```
#### 2.1.1. 如果模型输出中断，后续怎么处理？

### 2.2. 循环中还需要处理的事情
#### 2.2.1. 并发执行
一次需要调用多个工具，框架把`is_concurrency_safe=true`的工具进行并发执行
#### 2.2.2. 错误回灌
不是简答的把报错原封不动塞回去，而是要考虑包括但不限于以下事项：
* 工具超时 <font color="yellow">（暂时没想好怎么处理，给大模型这个超时信息，他可能直接判断先不用这个工具了，或者尝试几次后放弃）</font>
* 返回数据过大
* 错误信息冗长，怎么截断
* ……其他问题
#### 2.2.3. 迭代上限
达到迭代上限，框架会在主动进行几轮询问，让模型生成一个最终的完整回答返回给用户，保证最终回答是完整的
#### 2.2.4. 上下文压缩
#### 2.2.5. 权限拦截
#### 2.2.6. 用户中断
#### 2.2.7. 结构化输出
用户需要结构化输出，需要有机制规定模型的输出，如果格式不对需要进行纠正
### 2.3. 控制循环ReActConfig
ReActConfig的五个参数

| 参数 | 默认值 | 作用 |
|---|---|---|
| `max_iters` | 50 | 最多多少轮推理-行动迭代 |
| `structured_output_grace_iters` | 5 | 超过 `max_iters` 后额外允许的轮数，专门用来产出结构化输出 |
| `stop_on_reject` | `False` | 工具调用被拒绝时，是否立刻终止回复 |
| `interruption_message` | `'I notice the interruption. How can I help you?'` | 被中断时补的那句话 |
| `interruption_raise_cancelled_error` | `False` | 中断时是否抛 `CancelledError`，而不是正常结束 |

>max_iters之后的处理逻辑：  
>非结构化输出：一轮额外对话，塞一条`<system-reminder>`，设置`tool_choice `为none，被调用任何工具，让模型把先前的输出整理做最终回答。  
> 结构化输出：设置了`structured_schema`，最多`structured_output_grace_iters `轮，只使用产出结果化结果的工具，生成最终输出。
> 最终agent的`finished_reason`会是`exceed_max_iters`



## 问题
### 1. json schema中parameters的type属性是干什么
它既不是工具的参数类型，也不是工具的返回类型，他代表的是什么？
### 2. 关于ask_user工具调用流程的疑问
3.4 内置工具  
**原文：**\
`AskUser` 标"是"没有问题，它走的是框架自己的交互通道。第 12 章要自己写的 `ask_user` 则必须声明 `False`，因为它借权限系统的 `ASK` 来暂停对话；标成只读会走快速放行通道，弹窗根本不会出现。  
**我的问题：**  
为什么ask_user工具在执行前要被权限系统拦截，权限系统是询问用户是否允许执行某个动作的，ask_user这个动作为什么还要用户确认是否执行？  
难道是权限系统在询问用户时，把提问的问题替换成了ask_user的问题了吗，那这是怎么实现的？  
框架自己的交互通道是怎么实现的？  