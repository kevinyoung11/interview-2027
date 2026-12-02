# Agent

## Anthropic

"Agent" can be defined in several ways. Some customers define agents as fully autonomous systems that operate independently over extended periods, using various tools to accomplish complex tasks. Others use the term to describe more prescriptive implementations that follow predefined workflows. At Anthropic, we categorize all these variations as agentic systems, but draw an important architectural distinction between workflows and agents: Workflows are systems where LLMs and tools are orchestrated through predefined code paths.Agents, on the other hand, are systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks.

## LangGraph

Agent ~= control flow defined by an LLM 

# Frameworks




# LangGraph

## Graph

- State
The State schema serves as the input schema for all Nodes and Edges in the graph.

- Nodes
Just python functions.

- Edges
Connect the nodes.

- Graph
StateGraph(State) -> Add Nodes -> Add Edges

## Chain

Chat messages -> graph state
Chat models -> graph nodes
Binding tools to our chat model
Executing tool calls in graph nodes

- Messages
LangChain supports HumanMessage, AIMessage, SystemMessage, and ToolMessage

- Tools
They are useful nodes whenever you want a model to interact with external systems.
  - pass any function into ChatModel.bind_tools(function)
  - build input -> tool_call = llm_with_tools.invoke([HumanMessage(content=f"What is 2 multiplied by 3", name="Lance")])
  - invoke -> tool_call.tool_calls

## Router

Graph can 1-Return a tool call  2-Return a natural language response

We can think of this as a router, where the chat model routes between a direct response or a tool call based upon the user input.

## Agent

This is the intuition behind ReAct, a general agent architecture.

act - let the model call specific tools
observe - pass the tool output back to the model
reason - let the model reason about the tool output to decide what to do next (e.g., call another tool or just respond directly)

Loop

- Agents with Tools 
Execution results back to the LLM, ReAct for NEXT STEP.

- Agents with Memory
State is transient to a single graph execution.
LangGraph can use a checkpointer to automatically save the graph state after each step.
This built-in persistence layer gives us memory, allowing LangGraph to pick up from the last state update.
saving method : thread_id -> checkpointer -> langgraph state
memory -> langgraph state shared by every single graph execution.
A graph is a collection of checkpoints.

## Deployment
We built up to an agent with memory:
  act - let the model call specific tools
  observe - pass the tool output back to the model
  reason - let the model reason about the tool output to decide what to do next (e.g., call another tool or just respond directly)
  persist state - use an in memory checkpointer to support long-running conversations with interruptions

Concepts
  - LangGraph
    - Python and JavaScript library
    - Allows creation of agent workflows

  - LangGraph API
    - Bundles the graph code
    - Provides a task queue for managing asynchronous operations
    - Offers persistence for maintaining state across interactions
    
  - LangSmith Deployment (formerly LangGraph Cloud)
    - Hosted service for the LangGraph API
    - Allows deployment of graphs from GitHub repositories
    - Also provides monitoring and tracing for deployed graphs
    - Accessible via a unique URL for each deployment
    
  - LangSmith Studio (formerly LangGraph Studio)
    - Integrated Development Environment (IDE) for LangGraph applications
    - Uses the API as its back-end, allowing real-time testing and exploration of graphs
    - Can be run locally or with cloud-deployment. See below.
    
  - LangGraph SDK
    - Python library for programmatically interacting with LangGraph graphs
    - Provides a consistent interface for working with graphs, whether served locally or in the cloud
    - Allows creation of clients, access to assistants, thread management, and execution of runs

## State & Memory

### State Schema

TypedDict & Pydantic & Dataclasses
pydantic -> validate state schema structure.

### State Reducers

Specify how state updates are performed on specific keys / channels in the state schema.
Default overwriting state -> Branching -> Custom Reducers -> Messages -> Re-writing -> Removal
Common Reducers : add_message, operator.add
add_messages allows us to append messages to the messages key in our state

### Multiple Schema

Customize graphs with multiple schemas for more control over internal nodes or different input/output schemas

- Private schema 
Anything needed as part of the intermediate working logic of the graph
input / output schemas perform filtering on what keys are permitted on the input and output of the graph. -> graph = StateGraph(OverallState, input_schema=InputState, output_schema=OutputState)

### Trim and Filter Messages

Build a chatbot with long-term memory.
Filtering Messages -> cutting messages
Trim Messages -> set tokens limitation

### Message Summarization

Use LLMs to produce a running summary of the conversation.
Checkpointer: MemorySaver (an in-memory key-value store for Graph state.) : checkpointer -> save graph state -> persistence in memory 
memory = MemorySaver()
graph = workflow.compile(checkpointer=memory)
The checkpointer saves the state at each step as a checkpoint.

Threads : 
These saved checkpoints can be grouped into a thread of conversation.
Threads are like Slack channels, capturing grouped collections of state (e.g., conversation).

Summarization function: 
Decision how to summarize.

Long-term conversation with checkpointer -> 1-memory(In-memory checkpointer to persist memory of conversation) + 2-summarization

But, what if we want our Chatbot to have memory that persists indefinitely?

### Summarizing Message and External Memory

Advanced checkpointers that support external databases(etc.sqllite(Sqlite is a small, fast, highly popular SQL database.)/postgres)
SqliteSaver checkpointer
conn = sqlite3.connect(":memory:", check_same_thread = False)
conn = sqlite3.connect(db_path, check_same_thread=False)
memory = SqliteSaver(conn)

Using database like Sqlite means state is persisted! For example, we can re-start the notebook kernel and see that we can still load from Sqlite DB on disk.

### Summary
state : shared notebook(dict) in all nodes of a GangGraph, conclude: messages[], biz (query, results, intent, session_id, user_id, etc.), control (next) 
Reducer（归约器）: messages operator.add otherwise overwrite.
Checkpointer : Persistence mechanism, automatically saving current state checkpoint(快照) after every super-step of graph execution. And save to external memory such as memory, sqlite, postgres. Core -> persistence & memory & recovery from any checkpoint.
thread_id : Unique identifier to mark a continuous, independent chat or thread. interpreted as chat id. Isolation & Series connection, All checkpoints are series connected by the same thread id as a whole execution trajectory. When we call the graph again by the same thread id, The checkpointer will automatically find the latest checkpoint by the id, and loading back the state saved in it, as a starting point for this execution.

Chatbot = customize graph state scheme & reducer + trimming & filtering messages in graph state + memory produces running summary of conversation. 

## Human-In-the-Loop

Human-In-the-Loop : How to combine your agent with a human seamlessly.

Sensitive tasks : Some workflows need to off-load a certain task to a human and then later allow the agent to pick up from where the human left off.

Breakpoints : Stop your graph at specific steps in the workflow, and once stopped, we can wait for user approval(sensitive action), including writing to a database or writing to an external system. update graph state with user input, whether it's the result of delegating a task to a user, or simply allowing the use to modify or edit the existing graph state.

Build on memory and allows users to interact with agents.

Streaming : Observation of Human-In-the-Loop, A iterator yield latest state snapshot or updates after every super-step execution. 
Breakpoint : Control of Human-In-the-Loop

### Streaming
streaming allows us to emit the graph state at every step, and this sets up human-in-the-loop.
.stream - sync, .astream - async
stream mode : 
  1、values - streams full state of streams after each node is called, 
  2、updates - streams updates to state of graph after each node is called
  3、messages - metadata, messages/complete:full formed message, messages/partial:LLM tokens
Streaming tokens : .astream_events streams back events as they happen inside nodes.
Each event is dic with a few keys : 
  event : type of event that is emitted.
  name : name of event.
  data : data associated with the event.
  metadata : which contains langgraph_node, the mode emitting the event.
just use the chunk key to get the AIMessageChunk. 
The streamed objects have : event(Type) & data(State)

### Breakpoints
streaming allows us to emit the graph state at every step, and this sets up human-in-the-loop.
Three good use cases:
1 Approval : interrupt agent, surface state to user, allow use to accept an action.
2 Debugging : rewind the graph to reproduce or avoid issues.
3 Editing : modify the state with human's feedback

Super-step : Each sequential node is a separate super-step, while parallel nodes share the same super-step. 
![img_2.png](img_2.png)

Approval : compile graph with interrupt_before=["tools"] where tools is our tools node. This means the execution will be interrupted before the node tools.
``` python
memory = MemorySaver()
graph = builder.compile(interrupt_before=["tools"], checkpointer=memory)
```
We can also apply interrupt_before via API, we don't always have to define it in code.

``` python
thread = await client.threads.create()
async for chunk in client.runs.stream(
    thread["thread_id"],
    assistant_id="agent",
    input=initial_input,
    stream_mode="values",
    interrupt_before=["tools"],
)
```

we can proceed from the breakpoint just like we did before.

### Editing State & Human Feedback

How to directly edit the graph state and insert human feedback.

``` python
state = graph.get_state(thread)
state
graph.update_state(
    thread,
    {"messages": [HumanMessage(content="No, actually multiply 3 and 3")]}
)
```

Recovery from breakpoint.
``` python
for event in graph.steam(None, thread, stream_node="values"):
    event['messages'][-1].pretty_print()
```
Dummy node to inject human feedback explicitly through .update_state to update state of the graph, we use th as_node parameter to apply this state update as the specified node, human_feedback.

### Dynamic Breakpoints

The graph interrupted itself!

NodeInterrupt : Define a NodeInterrupt in node creation function.

### Time Travel

Debugging by viewing, replaying even forking prior states. It replays because it already knows this has been executed.
Graph.stream(None, {thread_id}) -> It just pick up from current state in the thread_id. 
Graph.stream(None, {checkpoint_id, thread_id})  -> The graph will kick off from a particular checkpoint. Rewind to any checkpoint within the thread.

Forking
We want to run from the same step, but different input! This is forking. We are able to fork a specified checkpoint and rerun our agent with that fork.
We're modifying the latest state in our messages key. And messages key uses the add_message reducer and this will override the message if you supply the ID. So all we gonna do is call messages, update state on messages.  
```python
forked_input = {"messages": HumanMessage(content="Multiply 3 and 3",
                                         id=to_fork['values']['messages'][0]['id'])}
```
Graph.update_state({thread_id}, {state: "I like cold brew"}) -> Forks the current checkpoint, creating a new one with new state.
Graph.update_state({checkpoint_id, thread_id}, {state: "I like"}) -> Forks the specified checkpoint, creating a new one with new state.
Graph.stream(None, {checkpoint_id, thread_id}) -> Re-invoke the graph from the forked checkpoint because the checkpoint has not been executed before. the graph runs, rather than simply re-playing.

## Building Your Assistant

Foundations: 
  - Agent
  - Core LangGraph abstractions
  - Memory
  - Incorporate human-in-the-loop

### Parallelization

The graph will wait for all of these to be completed before proceeding to step d.
However, within each step we don't have specific control over the order of the state updates!
In simple terms, it is a deterministic order determined by LangGraph based upon graph topology that we do not control.
However, we can use a custom reducer to customize this e.g., sort state updates.

Working with LLMs
Demo : gather context from two external sources (Wikipedia and Web-Search) and have an LLM answer a question.

### Sub-graphs

Creating and manage different states within different parts of your graph. This is really useful for multi-agent systems, like teams of agents that have their own state.
![img_3.png](img_3.png)

And we add our sub-graphs as nodes!
entry_builder.add_node("question_summarization", qs_builder.compile())
entry_builder.add_node("failure_analysis", fa_builder.compile())

```python
# Entry Graph
class EntryGraphState(TypedDict):
    raw_logs: List[Log]
    cleaned_logs: Annotated[List[Log], add] # This will be USED BY in BOTH sub-graphs
    fa_summary: str # This will only be generated in the FA sub-graph
    report: str # This will only be generated in the QS sub-graph
    processed_logs:  Annotated[List[int], add] # This will be generated in BOTH sub-graphs
```

output state of the subgraphs will contain all keys, even if they are unmodified.
The sub-graphs are run in parallel.

### Map-reduce

It is basically an efficient task, decomposition and parallel processing method.
Map: Break a task into smaller sub-tasks, processing each sub-task in parallel.
Reduce: Aggregate the results across all of the completed, parallelized sub-tasks.

.Send API -> allow you to pass any state that you want to any node! It does not have to align with OverallState.
```python
from langgraph.types import Send
def continue_to_jokes(state: OverallState):
    return [Send("generate_joke", {"subject": s}) for s in state["subjects"]]
```
Avoid to create many edges, it'll automatically generate them all for us based upon the size of this list here of subjects.
We can arbitrarily write to any node in this via the Send API, instead of through the key definition of OverallState.


### Research Assistant

We've covered a few major LangGraph themes:

Memory
Human-in-the-loop
Controllability

Now, AI's most popular applications: research automation. -> laborious work -> AI has considerable potential to assist with this. -> AI-based research and report generation workflows are a promising way to address this.

Building a lightweight, multi-agent system around chat models that customizes the research process.

1 Analyst: The analyst generation phase with human feedback.
2 Interview: Between each analyst we just created, and an expert, this expert is effectively a system that has access to some sources that we give it to answer questions. a -> Produce High quality questions, b -> Different sources like websites / index documents / web search (Tavily) / wikipedia search, c-> answer, d -> save interview -> write sections, A nice trick to summarize input through llm when query before search and answer. 
3 Parallelze (Map Reduce): Overall State -> initiate all interviews: feedback ? create_analyst : use MapReduce with a Send API kick off all those interviews in parallel. Once we received all those interviews, each interview's been summarized into a nice section -> Reduce prompt: going to take those individual sections and distill them into a final report. (Technical writer creating a report on overall topic, you have a team of analysts. The analysts have just done those interviews. You'll be given the collection of memos or sections. Think about them, summarize them, and some instructions for creating the report in terms of formatting.). You just have some minor steps to write a conclusion. write Intro and put them together.

SOP

---

Concept 1 -> Creating analysts Loop
1 create analysts
2 human feedback

---

Concept 2 -> Encapsulate this interview as a subgraph, internal states/message history, own internal sources. Use parallelization within the sub-graph to basically do web search and wikipedia search at the same time. And MapReduce to parallelize these interviews across all of our analysts. So we're tying together a bunch of cool concepts here, and then the final reduce phase where we basically write the report based upon all the sections. it's kind of like a reduced distillation of all those sections (write conclusion, write introduction, write report). Then put it together and we are done.

3 conduct interview (as a sub graph) -> builder.add_node("conduct_interview", interview_builder.compile()), interview builder has its own state.


## Long-Term Memory

Memory is a cognitive function that allows people to store, retrieve, and use information to understand their present and future.

### Short vs. Long-Term Memory

short-term: within session (thread) -> persist conversational history, allow interruptions in a chat(e.g., if user is idle or to allow human-in-the-loop) -> Checkpointer
long-term: Across session (thread) -> Remember information about a specific user across all chat sessions -> the LangGraph Store 

Memory Type:
short-term: chat histories, different techniques you can filter or summarize chat histories. summarization -> condensed representation of chat.
long-term: 
  human long-term memory -> Semantic-Facts-Bike / Episodic-Memories-Bike Ride / Procedural-Instructions-Motor skills.
  agents long-term memory -> Semantic-Facts-Facts about a user / Episodic-Memories-Past agent actions (e.g., Tools it tries to use) / Procedural-Instructions-Agent's system prompt.

Type ->
Facts: 
  Single Profile: user profile contains some general information. easily retrieved single representation, challenging to maintain as it grows larger.
  Collection: List of documents, e.g., ToDo list. Allows for smaller, narrowly scoped memories w/ easy addition of new information, Retrieval can be challenge as the list grows larger.

Episodic:
  Few shot: Prior reasoning trajectories. e.g., Tool using best practice & fail experiment. It just gives the agents some specific examples about prior things it's done, specifically prior tool calls to help guide its future use of that particular tool.

Procedural:
![img_4.png](img_4.png)
  Prompt iterative: Test papers -> Initial prompt -> generate tweets -> manual feedback -> re-generate prompt
  Instructions iterative

When to update
  Hot-path: During runtime, Real-time updates with transparency for use, Can affect UX / latency and degrade performance.
  Background: As a separate process, Lower risk of UX / performance degradation, Frequency of memory writing needs to be tuned.

### LangGraph Store

The LangGraph Memory Store provides a way to store and retrieve information across threads in LangGraph.
```python
from langgraph.store.memory import InMemoryStore
in_memory_store = InMemoryStore()
```

namespace -> dictionaries
key -> file names
value -> file contents

```python
# Save the memory
in_memory_store.put(namespace_for_memory, key, value)

# Search 
memories = in_memory_store.search(namespace_for_memory)
type(memories)

# Metatdata 
memories[0].dict()

# The key, value
print(memories[0].key, memories[0].value)

# Get the memory by namespace and key
memory = in_memory_store.get(namespace_for_memory, key)
memory.dict()
```

### Memory Schema + profile

Store string -> memories can be a single, continuously updated schema.

schema could be fail.

1 Complex schema could be hard to generate or extract by LLM
2 Extracting entire schemas from scratch can be inefficient or, even worse result in the loss of information. 

So
Trustcall -> open source library for updating JSON schemas developed by one of the engineers here at LangChain.
create_extractor -> model, schema(Tool -> the chat model can be enforced to produce output that adhere to this schema), tool_choice(Tells model to always attempt to extract for this schema)

self-correct to specific schema by validate and patch.

When we invoke the extractor, we get a few things:
messages: The list of AIMessages that contain the tool calls.
responses: The resulting parsed tool calls that match our schema.
response_metadata: Applicable if updating existing tool calls. It says which of the responses correspond to which of the existing objects.

### Memory Schema + Collection

We extended our chatbot to save semantic memories to a single user profile.
We also introduced a library, Trustcall, to update this schema with new information.

Sometimes we want to save memories to a collection rather than single profile.
Use Trustcall to update this collection.

```python
from pydantic import BaseModel, Field

class Memory(BaseModel):
    content: str = Field(description="The main content of the memory. For example: User expressed interest in learning about French.")

class MemoryCollection(BaseModel):
    memories: list[Memory] = Field(description="A list of memories about the user.")
```

Trustcall is a very nice way to both generate complex schemas and update them. The intuition under the Trustcall was the use of JSON patchs, and validation to check that the extracted object actually meets the provided schema. If it fails validation, Trustcall will attempt to JSON patch incorrections, and will do kind of a patch and validation loop until validation passes.

We need Trustcall enables the ability to create a list or collection of memories. All we do is just provide the enable_inserts = True.


### Build an Agent with Long-Term Memory

Pull together the pieces we've learned to build an agent with long-term memory.

The prior chatbot always reflected on the conversation saved to memories, Now Task_mAIstro will decide when to save memories, so that makes it an agent relative to the chatbot that always follows the same control flow. can save multi type of memory. In addtion to semantic memory, it can also save procedural memmory, which means it can save instructions about how to create ToDo items, that are provided by the user.


# Appendix

| 顺序 | 周次 | 课程／资料 | 类型与来源 | 优先级 |
|---|---|---|---|---|
| 1 | 第 1 周 | [Building effective agents](https://www.anthropic.com/research/building-effective-agents) | Anthropic 官方文章，理解 Agent 架构和编排选择 | **必学** |
| 2 | 第 1 周 | [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | Anthropic 官方文档与教程，实现工具调用循环 | **必学** |
| 3 | 第 1 周 | [Writing effective tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) | Anthropic 官方文章，设计工具接口与返回内容 | **必学** |
| 4 | 第 1 周 | [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | Anthropic 官方文章，管理上下文和长任务信息 | **必学** |
| 5 | 第 1–2 周 | [Agentic AI — Andrew Ng](https://www.deeplearning.ai/courses/agentic-ai) | DeepLearning.AI 视频课程，系统梳理设计模式，约 7 小时 45 分钟 | 选学，适合偏好视频讲解 |
| 6 | 第 2 周 | [Introduction to LangGraph — Python](https://academy.langchain.com/courses/intro-to-langgraph) | LangChain 官方课程，状态、记忆、人工介入与部署，约 6 小时视频 | **必学** |
| 7 | 第 3 周 | [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents) | DeepLearning.AI × Arize 课程，Tracing、评分器和对比实验，约 2 小时 16 分钟 | **必学** |
| 8 | 第 3 周 | [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | Anthropic 官方文章，理解 Agent 评测方法和随机性 | **必学** |
| 9 | 第 3–4 周 | [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | OpenAI 官方指南，数据集、指标、人工校准和持续评测 | **必学** |
| 10 | 第 4 周 | [Evaluate and optimize AI agents through structured experiments](https://learn.microsoft.com/en-us/training/modules/evaluate-optimize-agents/) | Microsoft Learn 官方课程，组织实验与评分标准，约 1 小时 6 分钟 | 选学，补充实验管理 |
| 11 | 第 5 周 | LangGraph 官方文档——[Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)、[Fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)、[Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 一组配套文档，掌握持久化、故障恢复和人工审批 | **必学** |
| 12 | 第 5–6 周 | [Monitor, evaluate, and operate multi-agent AI solutions in Azure](https://learn.microsoft.com/en-us/training/paths/aaai-4-monitor-evaluate-operate-multi-agent-ai-solutions-azure/) | 微软官方高级学习路径，重点学可观测性、成本性能和事故处理模块 | **必学，重点模块** |
| 13A | 第 7 周 | [Getting started with AgentCore](https://catalog.workshops.aws/agentcore-getting-started/en-US) | AWS 官方 Workshop，运行时、认证、记忆、监控和部署 | **与 13B 二选一** |
| 13B | 第 7 周 | [Build and Deploy Agents in Production](https://www.skills.google/paths/3802/course_templates/1633) | Google 官方课程，ADK 与云部署架构，约 45 分钟 | **与 13A 二选一** |
| 14 | 第 7 周 | [Agent Starter Pack](https://github.com/GoogleCloudPlatform/agent-starter-pack) | Google 官方工程模板，实践 CI/CD、评测与可观测性 | 选学，选择 Google 路线时推荐 |




---

# Plan And Todo List (before 2026.12.31)

---

1、常用问题准备 白天

2、简历 白天

3、基础学习（langgraph-项目） 白天

4、guitar 晚上

---

UNTIL -> 12.31 
1、说吧，原速
2、基础课程完成&笔记(输出) -> 项目上线
3、简历 -> 项目&核心技能
4、常用问题
5、1 interview attempt

---

Week 11.23 - 11.29
DONE：
1、常用问题(From JD) -> answer -> in memory 
2、CV -> complete -> memory
3、周六/日 -> interveiw MOCK
4、说吧 120 -> Intro + Solo -> Record 周六/日前
5、Video Project ING
6、Study plan LangChain(Framework) + Anthropic(Method) + Evaluation


---

# Interview Prepare

---

## Project

---

Menu
1、项目背景 & 目标用户 & 核心价值点
2、项目介绍 (业务 & 技术框架)
3、一次真实运行
3、项目难点 & 解决方案 (业务 & 技术)

---


这次需要把**选型依据、模块边界、代码执行链路和工程难点**连在一起。下面保留你确定的四部分，按“平台架构核心建设者”的口吻组织；个人贡献范围仍需与你真实分工一致。

其中，“一次完整运行”按当前源码说明完整路径；历史 Trace 只用于证明对应阶段，不把不同记录拼成一次已经成功的端到端运行。

**1．项目背景、目标用户与核心价值**

> 我们建设的是一个企业级 Agent 平台，Data Agent 是主要落地场景之一。
>
> 它要解决的业务问题是：经营分析需要跨越业务理解、数据获取、计算和结论组织，而这些步骤过去主要依赖人工衔接。
>
> 比如品类负责人发现交易额下降，真正需要完成的是一系列连续工作：确定比较周期和统计口径，判断从哪些维度拆解，查询相关数据，计算变化，再根据结果继续下钻。分析师知道怎么分析，但仍要反复完成查数、整理和计算；业务人员了解经营问题，却未必熟悉指标体系和数据入口。
>
> 所以我们的目标用户有两层：业务人员和分析师使用 Data Agent 完成任务；研发和业务方法维护者使用平台交付、升级分析能力。
>
> 对业务，核心价值是缩短从问题到有依据结论的路径；对分析师，是减少重复执行工作；对平台建设者，是把分析方法和运行能力沉淀下来，让新增场景能够复用。
>
> 这也决定了我们的技术目标：系统需要支持长任务、多轮追问、业务方法复用、真实数据计算和过程追踪。模型是其中的推理组件，平台负责组织它与业务系统协同工作。

可以再用一句话把技术挑战提出来：

> 困难在于，这条链路同时存在两种特性：模型需要根据结果动态决定下一步，而指标、时间、计算和状态又需要明确、可检查。平台架构需要同时容纳这两部分。

**2．项目介绍：先讲技术选型，再讲整体架构和运行装配**

**先讲选型：每个组件解决什么问题**

> 后端采用 Python 和 FastAPI，主要考虑模型生态、数据计算生态，以及异步网络调用和流式响应的集成。Data Agent 的主要耗时来自模型和外部调用，异步组织可以避免每个等待都占用独立工作线程；计算和阻塞操作则需要在相应边界处理。
>
> Agent 层使用 DeepAgents，底层执行与持久化使用 LangGraph。
>
> 两者分工不同：DeepAgents 提供文件操作、Skill、子 Agent 和上下文压缩等通用能力；LangGraph 提供状态图、检查点、中断和恢复机制。我们复用这些能力，把企业业务适配放在模型工厂、middleware、工具和运行服务等扩展点中。
>
> PostgreSQL 承载持久状态，包括会话记录、LangGraph 检查点、长期记忆和相关管理数据。检查点和长期记忆虽然都能使用 PostgreSQL，但语义不同：前者保存某次任务的执行状态，后者服务跨会话复用。
>
> Redis 用于部分通知、协调和轻量运行记录。例如长会话提示中的压缩事件窗口。它不承担任务执行的唯一事实来源。
>
> 前端使用 React，执行过程通过 SSE 增量输出。用户确认、取消等操作通过独立请求进入后端，再影响对应的执行任务。
>
> 可观测采用 Langfuse 的官方 LangChain 回调，同时保留平台自己的调用、用量和预算记录。Langfuse帮助分析执行过程，本地账本支撑运行汇总和预算控制。

这里可以主动交代选型取舍：

> 选择现有框架减少了通用执行机制的建设量，但也带来版本兼容、middleware 顺序、回调传播和恢复语义等集成问题。因此依赖版本被固定，关键扩展点需要通过实际框架执行测试验证。

**再讲整体架构：按责任划分，不按技术名词堆叠**

可以把平台概括成下面这张图：

```text
用户交互与管理
React / Chat / Agent、Skill、模型配置与发布
                    ↓
请求准备层
请求理解、业务规则、记忆准备、运行配置
                    ↓
Agent Runtime
模型工厂 → 执行图 → middleware → 子任务与工具
                    ↓
业务执行能力
查询规划、数据获取、Python计算、报告与文件
                    ↓
持久化与运行支撑
检查点 / 长期记忆 / 会话记录 / 文件与进度

贯穿执行过程：
Langfuse调用追踪 + 用量与预算账本 + 评测与回归
```

对应口述：

> 我把平台分成请求准备、运行装配、业务执行和运行支撑几个边界。
>
> 请求准备负责把当前问题和必要上下文交给运行层；运行装配负责确定实际模型、工具、Skill、存储和 middleware；业务执行负责规划、查数、计算和报告；运行支撑负责状态、文件、用量和过程记录。
>
> 业务方法主要通过 Skill 和相关业务模块提供，通用 Runtime 管理它们的生命周期。这样业务方法可以独立演进，也能避免单个业务 Agent 的特殊要求进入所有 Agent 的公共执行逻辑。

**最后讲运行装配：一个 Agent 是怎么被构建出来的**

> `graph_factory` 是重要装配入口。它读取 Agent 和运行配置，选择模型，准备工作目录、工具及 Skill，然后调用 `create_deep_agent` 构建执行图。
>
> middleware 在这里承担不同职责：准备有效记忆、发现 Skill、注入运行上下文、处理调用弹性、检查用量，以及压缩历史。
>
> 主 Agent 和子 Agent 的 middleware 栈分别装配。这一点很重要，主 Agent 配置了压缩或用量控制，不代表子 Agent 自动具有相同能力。
>
> 图也不一定每次重新构建。缓存路径会比较相关配置，例如日期、压缩比例和平台策略，变化后再重建；运行中的图不直接原地修改。与请求有关的身份和执行对象，则通过本次调用上下文传递。
>
> 我重点关注的是：哪些信息适合固定在图的构建快照里，哪些必须随请求变化。例如记忆空间可以来自平台配置，但实际用户必须在调用时解析，不能因为图复用就沿用上一个用户。

这是平台层较有代表性的能力：**区分构建期配置与请求期状态，避免缓存带来错误复用。**

实现入口：[graph_factory.py](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/runtime/graph_factory.py:420)。

**3．一次完整运行：结合代码看核心节点、输入输出和状态变化**

以“分析上周华东蔬菜的经营变化，并按品类继续下钻”为贯穿需求。下面讲的是启用相应业务能力时的源码路径，省略中间兼容门面。

```text
POST /v2/chat
  → chat._prepare_chat_v2_stream_response
      → 请求理解与业务规则准备
      → prepare_memory_augmented_prompt
  → runner.run_agent_stream_v2
      → orchestration.prepare_prod_stream_context
      → graph_factory.get_or_create_graph
          → workspace 与 Skill 准备
          → create_graph_for_agent
      → execution_service.build_stream_config
  → worker_v2
      → graph.astream
          → 模型节点
          → 工具或子 Agent
          → 新的状态与消息
          → 再次进入模型，或结束、暂停
      → 会话持久化、用量汇总、SSE收尾
```

**节点一：HTTP 入口准备请求，尚未开始主 Agent 分析**

> 请求首先进入 `chat.py`。在启用新请求理解的路径中，系统先做入口判断，再并行准备请求分类与业务规则召回。
>
> 这两个分支没有输入依赖，因此可以并行。代码同时处理取消和分支失败，避免一个分支已经失败，另一个仍无意义地运行。
>
> 这里产生的是请求类型、业务规则和运行信号，用来支持后续路由及上下文准备，还没有执行经营分析。

**节点二：准备本轮记忆，区分原始问题与有效输入**

> 随后调用 `prepare_memory_augmented_prompt`。它根据当前用户和 Agent 读取记忆，判断哪些条目与本轮任务直接相关，再构造有效输入。
>
> 原始用户问题、增强后的输入和结构化运行信号需要区分。这样诊断时能够知道：用户究竟说了什么，平台又补充了什么。
>
> 本轮记忆策略已经处理过后，运行信号会带上 `memory_recall_prepared`，避免后面的旧文件记忆路径再次全量注入。

**节点三：建立本次执行对象和状态身份**

> `prepare_prod_stream_context` 负责准备实际执行上下文。
>
> 它读取模型及运行配置，确定路由模型，创建 `QueryModelExecution`，取得用量和预算控制对象，准备会话，并在普通新轮次保存用户消息。
>
> 恢复请求走另一条处理：恢复原先模型路由及待确认状态，不把确认回答简单当成一条新的普通提问。
>
> 然后 `build_stream_config` 把 `session_id` 放入 LangGraph 的 `thread_id`，同时绑定本轮身份、回调、metadata 和图步数限制。

这里可以强调三个身份：

> 会话 ID 用于关联持续交互；请求 ID 标识本次进入；SDK 的 run ID 标识具体模型或工具执行。它们不能互相替代，一个会话也可能包含多个 Trace。

**节点四：准备 workspace 和 Skill，构建或取得执行图**

> Runtime 根据 Skill 绑定解析版本或标签，取得 artifact，校验内容摘要并准备本地缓存，再挂载到工作目录。
>
> 模型首先看到技能名称、描述和路径，按需读取完整说明。查询和报告等任务文件也保存在会话工作目录中。
>
> 图装配完成后，模型、工具、Skill、backend、checkpointer 和 middleware 才组成一次可执行的 Agent。

**节点五：进入图执行循环，模型决定下一步，程序执行具体动作**

> `worker_v2` 调用 `graph.astream`，消费消息、状态更新、完整状态和自定义事件，同时接收子图事件。
>
> 模型节点可能生成工具调用，工具执行后将结果进入状态，模型再根据结果决定下一步。需要独立任务时可以委托子 Agent；需要补充条件时可以中断等待；满足结束条件后输出最终回答。
>
> 业务上的“规划、查数、计算、报告”发生在这个循环中，但它不是所有请求都机械经过的一条固定流水线。

**节点六：执行计划和结果文件化**

> 查询计划保存后，执行工具接收计划编号，从运行状态中取得已经编译的参数。
>
> 同接口、同完整参数的请求可以合并或复用。返回数据保存完整文件，模型侧接收字段、行数、分页和文件路径等回执。后续计算可以读取文件，避免原始数据在每轮模型输入中重复出现。
>
> 执行回执还保留数据完整性。分页失败、达到上限或来源未解决，都不能被当作已经取得全量数据。

**节点七：处理长上下文或用户确认**

> 上下文持续增长时，压缩 middleware 会调整有效历史；需要用户确认时，LangGraph 保存检查点并暂停。
>
> 用户回答后，入口恢复对应中断，继续同一任务。程序必须准确定位中断 ID，尤其是多个并行确认，不能把一个批准结果广播给所有待确认项。

**节点八：汇总执行结果，同时完成展示和观测**

> 运行结束或暂停后，worker 汇总状态、用量、实际模型及耗时，保存回复和扩展信息，发送最终 SSE 汇总。
>
> 前端用事件还原过程；Langfuse记录调用关系和过程；本地账本保留用量及状态。这里的“执行完成”仍然不等于业务回答正确，正确性需要后续评测验证。

历史记录中，复杂的五指标、三时间窗口请求确实生成过计划，并有一次 Planner、一次规划模型调用的记录；但该请求明确停在规划阶段，不能据此声称上述全部节点都在同一会话中验收成功。

代码依据：[请求入口](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/app/routers/chat.py:1062)、[执行准备](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/runtime/orchestration.py:529)、[图流式执行](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/runtime/streaming/shared/worker_v2.py:644)。

**4．项目难点与解决方案：重点展开技术决策和可观测闭环**

**难点一：上下文管理要同时考虑容量、成本和信息损失**

> Data Agent 的上下文增长，主要来自历史交互、工具返回和文件读取。只依赖大窗口模型，会持续增加输入成本；简单截断，则可能丢失范围和计算依据。
>
> 我们采用分层处理：原始数据文件化，模型按需读取；执行条件保存在结构化状态中；有效历史由压缩中间件管理；持续业务要求由 Skill 承载。
>
> 压缩复用 DeepAgents 原生机制，平台只做配置与必要适配。模型窗口可用时，默认接近 85% 触发，保留最近约 10%；比例从 Apollo 本地配置快照读取，非法更新保留最近有效值。
>
> 我们还给摘要消息补稳定 ID，从根图实际应用的压缩更新中取事件，排除初始状态、子图和回放，再通过 Redis 去重统计近期压缩次数。
>
> 这里的设计取舍是：压缩增加一次调用，也可能损失细节，提前触发并不必然省钱。因此要同时观察输入规模、摘要成本、尾延迟和任务正确性，而不能只看窗口占用下降。

**难点二：长期记忆和 Skill 具有不同生命周期，加载入口还可能相互干扰**

> 长期记忆保存用户确认的持久信息，Skill 保存可发布的分析方法。
>
> 记忆通过 Store 按用户及配置空间组织，写入前通过原生中断确认；聊天入口用轻量模型判断本轮适用性。Skill 则通过版本或标签解析 artifact，校验摘要，准备缓存和 workspace。
>
> 难点在于，图和检查点会缓存一些状态。记忆更新后不能继续沿用旧文档；入口拒绝无关记忆后，也不能被后续全量注入绕过；Skill 来源变化后，旧目录元数据需要刷新。
>
> 我们分别用 `FreshMemoryMiddleware`、本轮记忆处理标记和 Skill discovery 状态处理这些问题。对持续要求，使用 pinned Skill，在正文被压缩移出后重新加载。
>
> 这一部分让我认识到，中间件单独正确还不够，必须核对信息从准备、注入、缓存到恢复的完整生命周期。

**难点三：恢复执行要理解重放语义，不能只保存一份状态**

> 检查点使任务能够暂停和继续，但恢复时可能重放节点。副作用发生在哪里，以及怎样识别已经完成的操作，都需要应用层处理。
>
> 记忆确认把真正写入放在批准之后；并行确认按中断 ID 恢复；分页执行区分同一次工具调用恢复和新发起的重试；计划根据当前任务归属使用。
>
> 当前局部写锁只能保护同一工具集合的读改写，不是跨进程事务控制。外部执行和检查点也不是同一个事务，因此不能承诺恰好执行一次。
>
> 我的重点是把状态恢复、重新计算和外部副作用分开，明确每一种失败可以怎样继续，以及哪些情况必须保留不确定状态。

**难点四：Langfuse 要记录真实调用关系，而不只是留下几条日志**

> Agent 的一轮任务可能包含主模型、子 Agent、工具、摘要、重试和模型切换。如果只记录最终回答和总耗时，无法判断问题出在哪里。
>
> 我们在 `build_stream_config` 中绑定官方 Langfuse `CallbackHandler`，并通过 `propagate_attributes` 传播 session、user 和 tags。模型和工具沿 SDK 的执行回调记录，尽量保持真实父子关系。
>
> 同时必须区分：session 可以关联多个 Trace，前置分类、记忆判断和主 Agent 不一定天然位于同一个根 Trace。诊断时要检查关联证据，不能因为在同一会话就假定调用链完整。
>
> 第三方回调外还有 `SafeCallbackProxy`，隔离回调异常，避免观测回调故障直接打断主任务。它还处理上传内容，例如从 Trace 输入副本中去除图片 Base64，但不改变模型实际收到的输入。
>
> 另一个细节是工具观测的绑定时机。代码在官方 `on_tool_start` 创建实际工具 observation 后再绑定相关上下文，避免错误关联到外围 ToolNode。
>
> 因此，可观测接入需要验证层级、归属、输入和异常行为，装上 SDK 并不等于链路已经可信。

**难点五：实际模型、重试、摘要和子任务的成本不能算错**

> 配置模型、路由模型和实际执行模型可能不同，尤其存在重试和 fallback 时。只按 Agent 配置中的模型统计，会漏掉或错误归属真实消耗。
>
> 平台用 `ActualModelTrackingCallback` 和 `ModelExecutionState` 记录每个 run ID、父 run ID、执行范围、实际模型、状态、耗时和用量。
>
> 同一个 run 的结束事件不会重复结算；SDK 在消息级和响应级重复提供的 usage 也需要处理。金额优先使用上游提供的计费记录，缺少时按模型价格信息估算，并保留估算标记和来源。
>
> 预算控制与观测回调分开：运行限制会记录超限状态，middleware 在后续调用前后检查。即使重试或切换模型，也不能把已经超限的状态当作清空。
>
> 这使我们能够区分调用次数、成功次数、失败尝试和最终结果。对于独立前置 Agent，也需要分别计量和汇总，不能只看 Main 的最后一次调用。
>
> 结果是成本能够解释和核对；但如果上游没有返回某次失败的 usage，就应记录缺失，不能假定失败没有成本。

实现依据：[Langfuse 回调](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/callbacks/langfuse.py:173)、[调用属性传播](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/logtrace/langfuse.py:52)、[实际模型追踪](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/callbacks/model_tracking.py:230)、[执行账本](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/runtime/model_execution.py)。

**难点六：评测需要同时检查结构、业务质量和证据质量**

> Langfuse能告诉我们执行发生了什么，评测需要进一步判断是否符合预期。
>
> 我把评测分成三类。
>
> 第一类是确定性能力测试，比如记忆隔离、取消后不写入、Skill 版本解析、恢复和分页行为，直接用程序断言。
>
> 第二类是结构化需求评测，对比指标、维度、时间、粒度、来源等结果。现有比较器使用约定的归一化和别名，不通过模糊相似度把错误字段判成正确。
>
> 第三类是回答质量评测。发布对比中的评分维度包括数值、口径、归因克制、证据、需求满足、闭环和表达，其中数值正确性权重高于表达。这样避免一份语言流畅但数据错误的报告获得过高评价。
>
> 评分结果也要可复核。当前评分卡读取评测工具实际提交的结构化参数，重新计算分数，而不是解析 Markdown 报告猜测数值。缺少评分数据时，明确返回未生成或数据不足。
>
> 诊断证据同样需要治理：我们分别提取当前用户输入、最终回答、工具过程和评分理由，避免从完整会话开头截断后，把旧问题拿来评价当前回答。
>
> 最终形成的是“真实运行 → Trace 与结果 → 分类错误 → 修改 → 固定条件回归”的闭环。它允许我们知道改善了什么，也保留尚未解决的失败。

可以用已有实验收尾：

> 一次固定模型、输入和预算的分类实验中，60 条独立验收样本正确数从 37 条提高到 50 条，中位耗时基本持平，P90 上升。这是局部改善证据，不代表线上整体任务成功率。
>
> 同样，当前定向测试仍有压缩后超预算的失败场景，因此我不会把平台描述成全部验证通过。平台能力、局部质量和业务收益，需要分别给出证据。

评测依据：[结构化评测执行器](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/evaluations/query_understanding_v3_eval/runner.py)、[发布评分卡](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/evaluations/release_scorecard.py)、[诊断证据构建](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/backend_deepagents/modules/evaluations/trace_evidence.py)。

最后，个人贡献可以这样收束：

> 我在这个项目里的核心工作，是把模型能力接入一个能够持续运行和演进的企业系统。
>
> 技术上，我需要同时理解框架执行、middleware、状态持久化、模型调用和事件传递；业务上，需要知道哪些信息可以交给模型判断，哪些必须保存为明确合同和事实。
>
> 我尤其关注三个边界：构建期配置与请求期状态，模型上下文与业务事实，以及执行完成与业务正确。
>
> 把这些边界落实到代码，再通过真实调用记录和评测验证，是我在这个项目中最有代表性的技术积累。









---






可以，按这四部分展开。贯穿全文的主线是：

**业务需要完成经营分析 → 为什么需要建设平台 → 平台如何完成一次任务 → 复杂任务背后的难点如何解决。**

下面是一版可以直接口述的内容，不展开工具协议和访问控制。

**1．项目背景：为什么要做这个项目**

> 我们做这个项目，最初是为了解决经营分析中的效率和使用门槛问题。
>
> 比如业务人员发现昨天交易额下降，通常要先确定比较周期，再查看城市、品类、用户等不同维度，去多个看板查询和导出数据，计算变化，最后整理成分析结论。整个过程既需要熟悉指标口径，也需要知道数据在哪里、应该按什么步骤分析。
>
> 大模型提供了一个新的交互入口：用户直接描述问题，由系统组织查数、计算和分析。但要把它用于真实业务，单纯接一个聊天模型还不够。它需要理解企业指标，使用正确的分析方法，处理多轮追问，并基于真实数据完成任务。
>
> 因此，我们以 Data Agent 为代表场景，建设一个企业级 Agent 平台。业务侧的目标，是降低获得可信分析结果的门槛；平台侧的目标，是把模型调用、上下文管理、业务方法、工具执行和效果评测沉淀成公共能力，避免每个 Agent 重复建设。
>
> 从架构角度，我关注的是：一个分析能力如何从单次演示，变成可以配置、升级、追踪和持续改进的业务系统。

这两项适合放在**项目背景之后、技术架构之前**。整体顺序调整为：

**项目背景 → 目标用户与核心价值 → 项目介绍（业务与技术）→ 一次真实运行 → 项目难点与解决方案。**

目标用户要区分业务使用者和平台建设者，价值则对应各自要完成的任务。

**目标用户：逐字稿**

> 我们的目标用户主要有三类。
>
> 第一类是业务经营人员，比如负责城市、品类或用户运营的同学。他们知道自己关注什么业务问题，但未必熟悉所有指标口径、数据入口和计算方式。他们需要直接提出问题，通过追问逐步获得有数据依据的结论。
>
> 第二类是业务分析师。他们具备分析能力，但一次分析中仍有大量重复工作，包括查数、整理数据、计算对比和组织报告。平台希望帮助他们完成这些准备工作，让他们把更多精力放在解释变化、验证假设和判断业务行动上。
>
> 第三类是内部 Agent 和分析能力的建设者，包括研发及业务方法维护者。他们需要把指标知识、分析流程和脚本接入平台，形成可以发布、升级和复用的能力，而不是每个场景重新开发一套系统。
>
> 所以，Data Agent 面向业务人员提供分析入口，底层平台同时服务能力建设者。两者共同决定了平台既要易用，也要可维护。

**核心价值：逐字稿**

> 围绕这些用户，我把项目的核心价值归纳为四点。
>
> **第一，降低分析门槛。** 用户可以从业务问题出发，不必先知道使用哪个接口、字段或分析脚本。系统帮助完成需求理解和执行组织，但对存在歧义的条件仍需要澄清。
>
> **第二，缩短获得分析结果的路径。** 对分析师而言，价值在于减少查数、整理、重复计算和报告编排中的机械工作，并支持在已有任务上继续下钻。是否真正节省时间，要通过完整任务耗时和人工介入情况衡量。
>
> **第三，让分析方法可以复用。** 将业务专家的方法沉淀成 Skill，将用户确认的偏好保存为长期记忆，减少每次重新说明和从头组织流程的成本。同时区分标准方法与个人偏好，避免相互覆盖。
>
> **第四，让能力能够持续运营。** 平台统一处理配置发布、版本、上下文、执行状态和过程记录。新增分析场景时，可以复用运行基础；出现错误时，也能够沿实际执行过程定位和修复。
>
> 对我来说，项目最终追求的是：**让用户更容易完成分析，让分析师减少重复劳动，让建设者更高效地交付和迭代业务能力。**

价值点与技术设计可以这样对应，后面展开架构时就有依据：

| 用户价值 | 支撑它的平台能力 | 应观察的结果 |
|---|---|---|
| 更容易提出和完成分析需求 | 需求理解、澄清、业务知识与执行合同 | 任务完成情况、用户修正次数 |
| 减少分析中的重复劳动 | 工具执行、计算、报告流程、任务续接 | 完整任务耗时、人工介入次数 |
| 复用分析方法和用户习惯 | Skill、长期记忆、版本管理 | 方法复用情况、记忆误用情况 |
| 更快接入和迭代新场景 | 配置发布、公共运行能力、追踪与评测 | 接入周期、问题定位与回归效率 |

讲完这一段，可以自然转入技术架构：

> 为了实现这些价值，我没有把所有业务要求都堆进一个大 Prompt，而是按照信息生命周期和执行责任，把平台拆成管理、运行和业务能力几个部分。接下来我结合一次真实任务，说明它们如何协同工作。

其中，“降低门槛、缩短路径”等是价值目标；面试里讲“最终改善了多少”时，再补充有证据的业务数据。


这一部分先让面试官理解：**项目服务于真实分析任务，平台建设来源于业务复杂度。**

**2．项目介绍：业务怎么使用，技术怎么支撑**

> 从业务上看，Data Agent 支持的是一条连续的分析过程。
>
> 用户可以先查一个指标，再追问变化原因，然后下钻到具体品类或用户分层，最后要求形成报告。系统需要保留仍然有效的时间、范围和分析目标，同时识别哪些内容发生了变化。
>
> 为了支撑这个过程，我把平台分成管理、执行和业务能力三个部分。
>
> 管理部分负责 Agent 的配置与发布，包括模型、提示词、技能绑定和相关业务资产。执行部分负责接收任务、组织模型与子任务、保存状态、处理暂停与恢复，并记录耗时、调用和成本。业务能力部分则承载指标知识、查询能力、分析方法和报告流程。
>
> 技术上，后端使用 FastAPI，Agent 执行基于 DeepAgents 和 LangGraph，前端使用 React。PostgreSQL 承载会话检查点、长期记忆和相关管理数据，Redis 支撑部分协调及轻量运行记录，工作目录保存任务文件和技能资源。
>
> 但这些组件只是基础。真正重要的是信息如何分工。
>
> 当前会话保存的是“这次任务正在做什么”；长期记忆保存用户确认的持久偏好；Skill 保存可复用的分析方法；指标目录和查询结果提供业务事实。它们的来源、有效期和更新方式不同，需要分别管理。
>
> 例如，“这次分析杭州上周的数据”属于当前任务；“金额默认以万元展示”可以成为用户偏好；“异常分析先判断总盘，再逐层拆解”可以沉淀为 Skill；“杭州上周交易额是多少”必须来自实际查询。
>
> 我认为平台架构的关键，就是让这些信息在合适的时机进入模型，并保持各自的责任边界。

这里可以顺势突出个人贡献：

> 我重点做的是把这些边界落实到运行链路：什么内容进入上下文，什么时候加载技能，哪些状态需要持久化，恢复时如何继续，以及如何通过实际调用记录验证行为。

**3．一次真实运行：让面试官看到系统怎样协同工作**

这里建议使用有记录的真实请求，避免把假设流程讲成实际执行结果。

> 我举一个实际验证过的复杂请求：
>
> “华东蔬菜组，10 月 6 日到 12 日的交易额、销量、曝光、转化率和缺货率，按采购一级分类和 SPU 下钻，同时看同比和环比。”
>
> 这次用户明确要求只生成查询计划，所以实际验证范围到规划完成，没有执行取数和分析。
>
> 这个请求看起来只有一句话，实际上包含五个指标、地域和品类范围、两个下钻维度，以及三个时间窗口。
>
> 进入系统后，首先要结合参考日期理解时间，同时保留用户给定的具体端点。然后把地域、品类等表述对应到业务实体，检索指标和来源，判断各个来源是否支持这些维度和时间要求。
>
> 系统随后把已经确认的需求编译为执行计划。计划需要记录具体来源字段、时间范围和分组条件，不能只返回一段“准备查询这些数据”的说明。
>
> 这次记录中的五个指标，最终都对应到 `a001576` 的实际字段，例如交易额对应 `orderFinishAmt`，曝光对应 `exposureAppVisitNbr`。主期、同比和环比分别保留独立窗口。
>
> 在一次实际复验中，系统生成了计划，只发生了一次 Planner 调用和一次规划模型调用。不过页面总耗时约两分二十九秒，说明计划生成能力已经被观察到，性能仍有改进空间，不能说整条链路已经优化完成。
>
> 这个案例还说明了一点：平台能力是按需参与的。这次不能声称长期记忆、上下文压缩和所有 Skill 都被触发；它验证的是复杂需求进入计划的链路。长期任务和持续追问，才会进一步考验上下文、技能加载和状态恢复。

这个案例讲完，面试官已经知道系统在做什么，接下来再深入内部机制就自然了。

**4．项目难点与解决方案：从业务问题深入到技术实现**

这一部分建议围绕五个问题展开，每个都按照“为什么难—怎么设计—怎么实现—结果与代价”的顺序讲。

**难点一：分析任务越来越长，怎样控制上下文，又不丢失有效条件**

> 第一个难点是长任务的信息管理。
>
> Data Agent 连续下钻时，会产生大量历史消息、工具参数、查询结果和中间计算。如果全部带入后续模型调用，成本和延迟会持续增长，还可能超过上下文窗口；如果直接删除，又可能丢失用户确认过的条件。
>
> 我的设计是分别处理工作上下文、结构化状态和原始证据。
>
> 模型当前需要理解的历史，由压缩机制管理；计划、已确认条件等关键执行信息，由结构化状态保存；详细数据和文件保留回查入口。这样不会要求一段摘要同时承担全部职责。
>
> 实现上，我们复用 DeepAgents 原生压缩中间件。模型提供窗口信息时，默认接近窗口的 85% 触发，保留最近约 10% 的上下文，触发比例通过配置管理。缺少窗口信息的模型走 SDK 的另一套兜底策略。
>
> 压缩前，原生机制会尝试保存被移出的历史，再把摘要和历史路径提供给后续模型。平台还给摘要补充稳定 ID，避免检查点回放或流式重连时，把同一次压缩重复统计。
>
> 对频繁压缩的会话，我们给用户非阻断提示，建议完成当前任务后换新会话。
>
> 最终得到的是可配置、可观察的上下文管理能力，而不是无限上下文。摘要仍然有损，历史保存也可能失败，所以关键数值和执行条件不能只依赖摘要。

这里体现的个人能力是：**你理解模型窗口限制，也知道哪些信息应该由模型管理，哪些必须由程序承载。**

**难点二：用户习惯需要复用，但历史信息不能干扰新任务**

> 第二个难点是个性化和信息污染之间的平衡。
>
> 用户可能希望系统记住报告格式、分析顺序和个人关注点，这能减少重复表达。但如果把过去的报告结论直接当成记忆，新任务就可能受到过期信息影响。
>
> 我们把长期记忆设计成用户确认的持久信息，而不是自动保存全部对话。
>
> 写入通过 `remember` 工具完成。工具先暂停执行，展示拟保存内容，用户确认后才写入 PostgreSQL。如果用户编辑了文本，以编辑后的内容为准，并把实际保存结果返回模型。
>
> 记忆按用户和配置的记忆空间隔离，因此可以跨会话使用，但不会和当前会话的检查点混在一起。
>
> 读取时，当前聊天主链路会把记忆文档拆成条目，再由轻量模型判断本轮适用性，经过阈值过滤后注入。例如，大盘归因方法适合经营波动分析，但不应该因为用户问题里也出现“分析”两个字，就套用到页面用户画像上。
>
> 我们还处理了重复加载问题：入口已经准备好本轮记忆后，通过运行标记让原来的文件记忆中间件跳过再次注入，避免精筛之后又把全部记忆加载回来。
>
> 结果是实现了跨会话偏好复用、确认后写入和适用性判断。代价是多一次模型判断，而且当前超时路径存在回退到旧式全量提示的策略，这个效果需要继续评估。

这里突出：**记忆系统的难点不仅是存储，还包括内容价值、适用范围和失效行为。**

**难点三：如何把业务专家的方法变成可维护的平台能力**

> 第三个难点是业务方法的沉淀。
>
> 不同任务需要不同流程。异常归因、用户画像和品类分析，使用的维度、步骤和结论要求都不一样。如果全部写进系统提示词，内容会越来越大，也难以单独升级。
>
> 我们用 Skill 承载这些方法，把说明、参考资料和脚本组织成可版本化的交付物。
>
> 加载分成两个层次。首先在运行准备阶段解析 Agent 绑定，确定具体 Skill 版本，下载并校验 artifact，再挂载到会话工作目录。随后在模型侧采用渐进式加载：先暴露名称、描述和路径，匹配任务后再读取完整说明。
>
> 版本解析支持固定版本和标签。标签需要先解析到具体版本；下载后检查摘要和包内路径，准备完成后再切换到版本缓存，避免加载到不完整内容。
>
> 对持续生效的报告格式要求，可以使用 pinned Skill。正文还在上下文时复用，被压缩移出后再加载，这也解决了 Skill 与上下文压缩之间的协同问题。
>
> 一个容易忽略的难点是旧检查点。SDK 会缓存技能目录，甚至缓存空目录。工作目录或来源变化后，如果不清理旧元数据，模型可能一直看不到当前技能。因此我们在发现中间件里检查来源变化，并在恢复后的模型调用前再次处理。
>
> 结果是，分析方法能够独立发布、复用和追踪版本。平台新增一种分析方法时，不必把全部逻辑塞进主 Agent。但 Skill 仍然是方法与执行说明，重要的确定性约束还需要由程序校验。

这里突出：**你把业务知识做成了具有生命周期的工程交付物，而不只是写提示词。**

**难点四：用户追问、确认或执行中断后，怎样继续正确的任务**

> 第四个难点是任务状态的连续性。
>
> 用户可能在同一会话里先查总盘，再下钻到品类；也可能回答一个澄清问题，或者在分页失败后要求继续。如果每次都重新开始，容易丢失条件；如果直接复用旧状态，又可能把上一轮结果带入新任务。
>
> 我们明确区分会话、业务轮次和一次执行请求。
>
> LangGraph 使用应用的 `session_id` 作为 `thread_id`，通过 PostgreSQL 检查点保存图状态。需要用户确认时使用原生中断，回答后恢复原任务，而不是把答案当成一条全新需求。
>
> 同时，计划保存用户、会话、Agent 和当前轮次等归属信息。执行时根据保存的计划继续，避免模型重新拼装一套已经偏离原需求的参数。
>
> 分页进度也需要单独处理。原生恢复可能重放工具节点，因此同一次调用恢复和新发起的一次重试，要采用不同的续接逻辑，不能简单地看到“已经执行过”就跳过。
>
> 结果是，平台具备了澄清续接、计划归属校验和分页续接能力。但检查点不等于外部调用恰好执行一次，跨系统的不确定性仍需要单独处理。

这里突出：**你理解有状态执行、生命周期和重放语义。**

**难点五：怎样判断系统真的改善了，而不是某个示例看起来成功**

> 最后一个难点是验证。
>
> Agent 的失败可能发生在很多位置：需求理解错了、记忆选错了、Skill 不适用、查询参数不完整，或者数据取得不全。只看最终回答，很难知道应该改哪里。
>
> 我们通过真实 Trace，把用户输入、模型调用、工具过程和最终结果关联起来，再做分层回归。比如压缩关注条件保留和预算，记忆关注误用，Skill 关注选择与版本，执行关注完整性和恢复。
>
> 评测证据本身也需要检查。过去如果直接从完整会话 JSON 开头截取内容，诊断模型可能拿最早的问题和当前回答比较，得出错误判断。现在会分别提取当前用户输入、最终回答和工具过程，避免这种结构性误判。
>
> 结果上，我会区分已经交付的平台能力、样本验证结果和线上业务收益。定向测试通过，不能替代真实任务验收；某个分类实验准确率提高，也不能代表整个平台的任务完成率。
>
> 作为平台负责人，我更看重的是形成持续定位和改进的能力：一个问题出现后，能够找到第一个偏离预期的环节，判断应该改业务配置、Skill、提示词还是运行代码，并用相同口径复验。

**最后，用这段收住个人贡献和项目价值**

> 从业务上，这个平台让自然语言分析从一次问答，延伸到可以持续追问和下钻的任务过程。
>
> 从技术上，我重点解决的是几类信息和状态如何协同：当前任务怎样保留有效条件，用户偏好怎样跨会话复用，分析方法怎样独立升级，以及中断后怎样继续执行。
>
> 我的技术能力主要体现在，把这些业务要求拆解成明确的生命周期、执行合同和失败行为，再落实到框架扩展、存储设计、配置管理和验证流程中。
>
> 目前能够确认的是这些机制已经落地，并有对应代码和验证记录。业务效率、整体成本和线上成功率的改善，需要根据实际运营数据说明，我不会用局部验证替代这些结论。

真实运行依据：[复杂请求验证记录](/Users/yangyang03/.codex/worktrees/c763/agent-runtime/docs/verification/2026-11-05-qu-planner-regression.md)。上述运行案例只覆盖计划生成，没有将未执行的取数、分析或未观察到的平台能力写成实际结果。

