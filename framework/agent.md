# 代理

## 开源项目
* [CrewAI](https://github.com/joaomdmoura/crewAI)


## Memory
* [Agents with Memory](https://superagi.com/towards-agi-part-1/)

Short-Term Memory (STM): It is the Main Context that is fed to the LLM in runtime. It has a limited size which depends on the context window length of the LLM.

Long-Term Memory (LTM): It is the External Context which is stored on disk. Before every LLM call the agent retrieves relevant information from LTM and uses it to edit the STM. And after LLM call the agent writes relevant information from the output into the LTM.

* [Short-term vs. long-term LLM memory: When to use prompts vs. long-term recall](https://randomtrees.medium.com/short-term-vs-long-term-llm-memory-when-to-use-prompts-vs-long-term-recall-0f78e39f9929)



## Multi-Agent Mode
* [LangGraph Simplified: Master Custom AI Agent Creation](https://www.youtube.com/watch?v=R-o_a6dvzQM&t=458s)
* [graph_websearch_agent](https://github.com/john-adeojo/graph_websearch_agent) 实现了多Agent的逻辑功能。
