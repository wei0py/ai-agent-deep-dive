# AI Agent 技术深挖

这里收录每晚大约 8:23（北京时间）发出的 AI Agent 技术深挖。正文按当时发出的内容保存，没有改写。

2026-10-15 到 2026-10-22，每天讲一条；从 2026-10-23 起，每天讲两条。2026-10-15 当天先发了第一期 MCP，晚上又发了 RAG 分块，所以这一天有两条。

## 目录结构

- `notes/YYYY-MM-DD.md`：当天发出的深挖原文。
- `topics.md`：按主题归类的技巧索引，并单独列出和算力、推理、缓存、速度相关的条目。
- 本页：按日期排列的索引。

收录范围：2026-10-15 至 2027-01-01，共 79 天、151 条。这期间每天都有发出的原文，没有缺页。之后每天继续以 `notes/YYYY-MM-DD.md` 收录，并同步更新本页日期索引和 `topics.md`。

## 按日期索引

- [2026-10-15](notes/2026-10-15.md)：MCP（Model Context Protocol）；RAG 分块（Chunking）
- [2026-10-16](notes/2026-10-16.md)：RAG 重排序（Rerank）
- [2026-10-17](notes/2026-10-17.md)：结构化输出（Structured Outputs）
- [2026-10-18](notes/2026-10-18.md)：提示词缓存（Prompt Caching）
- [2026-10-19](notes/2026-10-19.md)：上下文压缩（Context Compaction）
- [2026-10-20](notes/2026-10-20.md)：编排者-工作者模式（Orchestrator-Workers）
- [2026-10-21](notes/2026-10-21.md)：评估者-优化者模式（Evaluator-Optimizer）
- [2026-10-22](notes/2026-10-22.md)：路由模式（Routing）
- [2026-10-23](notes/2026-10-23.md)：Agent Skills（技能包 / 渐进式披露）；A2A 协议（Agent2Agent）
- [2026-10-24](notes/2026-10-24.md)：Handoffs（交接模式）；Computer Use（电脑操控 Agent）
- [2026-10-25](notes/2026-10-25.md)：文件化 Agent 记忆（Memory Tool）；子 Agent 上下文隔离
- [2026-10-26](notes/2026-10-26.md)：程序化工具调用（Programmatic Tool Calling）；Agent 测试时算力扩展（Agentic Test-Time Scaling）
- [2026-10-27](notes/2026-10-27.md)：工具搜索与延迟加载（Tool Search / defer_loading）；Agent 护栏（Guardrails）
- [2026-10-28](notes/2026-10-28.md)：代码执行工具（Code Execution）；轨迹评分（Trace Grading）
- [2026-10-29](notes/2026-10-29.md)：人工审批中断（Human-in-the-loop）；AGENTS.md（编程 Agent 项目说明书）
- [2026-10-30](notes/2026-10-30.md)：Sessions（会话记忆）；MCP Apps（交互式 UI 扩展）
- [2026-10-31](notes/2026-10-31.md)：Sandbox Agents（沙箱 Agent）；Think 工具（回合内停顿推理）
- [2026-11-01](notes/2026-11-01.md)：工具调用示例（Tool Use Examples / input_examples）；Agent 作为工具（Agents as Tools / as_tool）
- [2026-11-02](notes/2026-11-02.md)：Adaptive Thinking（自适应思考 / 工具间交错推理）；Lifecycle Hooks（RunHooks / AgentHooks）
- [2026-11-03](notes/2026-11-03.md)：Apply Patch（结构化补丁编辑）；Agent 评测设计（能力评测 vs 回归评测）
- [2026-11-04](notes/2026-11-04.md)：工具结果清理（Tool Result Clearing）；Sandbox Agent Memory（跨次运行记忆）
- [2026-11-05](notes/2026-11-05.md)：思考块清理（Thinking Block Clearing）；Agent Dreams（记忆梦境）
- [2026-11-06](notes/2026-11-06.md)：回合中途转向（Mid-turn Steering）；Managed Agents 记忆库（Memory Stores）
- [2026-11-07](notes/2026-11-07.md)：浏览器操控工具（Browser Use）；顾问工具（Advisor Tool）
- [2026-11-08](notes/2026-11-08.md)：动态过滤（Dynamic Filtering）；MCP 征求输入（Elicitation）
- [2026-11-09](notes/2026-11-09.md)：回合中途系统消息（Mid-conversation System Messages）；回合中途工具变更／内联工具（Inline Tools）
- [2026-11-10](notes/2026-11-10.md)：Effort 参数（努力程度）；MCP Tasks（异步任务扩展）
- [2026-11-11](notes/2026-11-11.md)：按需压缩（Compaction on demand）；多轮往返请求（MRTR）
- [2026-11-12](notes/2026-11-12.md)：消息线程（Message Threads）；Shell 工具（Shell Tool）
- [2026-11-13](notes/2026-11-13.md)：动态工作流；Fast mode（快速模式）
- [2026-11-14](notes/2026-11-14.md)：定时部署（Scheduled Deployments）；多 Agent 协作（Responses API Multi-agent）
- [2026-11-15](notes/2026-11-15.md)：结果核验（Outcomes）；决策 API（Gemini Decisions API）
- [2026-11-16](notes/2026-11-16.md)：自托管 Managed Agents（Self-hosted Claude Managed Agents）；会话预算（Session budgets）
- [2026-11-17](notes/2026-11-17.md)：自动审批（Automatic Review）；MCP 隧道（MCP Tunnels）
- [2026-11-18](notes/2026-11-18.md)：异步工具调用（Async tool calling）；托管凭证（Gemini Credentials API）
- [2026-11-19](notes/2026-11-19.md)：定时自动化（Scheduled Automations）；自托管环境（Gemini Self-hosted Environments）
- [2026-11-20](notes/2026-11-20.md)：后台完成窗口（Background completion windows）；沙箱预热（Pre-warmed sandboxes）
- [2026-11-21](notes/2026-11-21.md)：生成式 UI 协议（A2UI）；用单一代码 REPL 替代动作菜单
- [2026-11-22](notes/2026-11-22.md)：MCP 事件扩展（Events）；时间感知（Time awareness）
- [2026-11-23](notes/2026-11-23.md)：极速档（Ultrafast mode）；MCP 服务器名片（Server Cards）
- [2026-11-24](notes/2026-11-24.md)：GPT-Live 委托（Delegation）；Skills over MCP（MCP 技能扩展）
- [2026-11-25](notes/2026-11-25.md)：内容切片（Content slicing）；OAuth 客户端凭证（OAuth Client Credentials）
- [2026-11-26](notes/2026-11-26.md)：Code Mode（用代码编排工具调用）；工具检索（Tool Retrieval）
- [2026-11-27](notes/2026-11-27.md)：MCP 文件传输（Files）；多模态函数结果（Multimodal function responses）
- [2026-11-28](notes/2026-11-28.md)：12 小时提示缓存（12-hour prompt caching）；企业托管授权（Enterprise-Managed Authorization）
- [2026-11-29](notes/2026-11-29.md)：保险库凭证（Vaults）；会话产物（Files and artifacts）
- [2026-11-30](notes/2026-11-30.md)：会话 Webhook（Session webhooks）；Agent 插件包（Plugins）
- [2026-12-01](notes/2026-12-01.md)：会话设置热更新（Update session settings）；按回合拉取记录（Fetch items and turns）
- [2026-12-02](notes/2026-12-02.md)：提示缓存诊断（Prompt Cache Diagnostics）；OpenAI 决策 API（Decisions API）
- [2026-12-03](notes/2026-12-03.md)：会话中途更新（send_context_update）；Live API 思考层级（thinking_level）
- [2026-12-04](notes/2026-12-04.md)：会话恢复（Session resumption）；回合中途系统指令（system_input）
- [2026-12-05](notes/2026-12-05.md)：跨会话记忆（Memory）；跨会话历史（History）
- [2026-12-06](notes/2026-12-06.md)：持久化隐式缓存（Durable implicit caching）；上下文窗口压缩（Context window compression）
- [2026-12-07](notes/2026-12-07.md)：实时语音翻译（Live Translation）；推理钩子文件检查（Inference hooks file checks）
- [2026-12-08](notes/2026-12-08.md)：极简外壳（Freehand）；代理标尺双环搜索（DuoDiscover）
- [2026-12-09](notes/2026-12-09.md)：上下文书签（Context Bookmarking）；资产生命周期（Ouroboros）
- [2026-12-10](notes/2026-12-10.md)：投机宽取、按需窄答（SWAN）；多粒度树记忆（MGTM）
- [2026-12-11](notes/2026-12-11.md)：信念驱动的技能适配（B-Mem）；编排探索（LOrE）
- [2026-12-12](notes/2026-12-12.md)：干预式局部重放（Intervened Partial Replay, IPR）；在失败处分叉检验外壳改动（ASSAY）
- [2026-12-13](notes/2026-12-13.md)：前瞻动作训练（ForeAct）；图上下文自管理（Self-Context）
- [2026-12-14](notes/2026-12-14.md)：工具接口虚拟化（ToolVisor）；给 Agent 一个专用求助工具（Flag or Proceed）
- [2026-12-15](notes/2026-12-15.md)：并行上下文管家（Endless-Context-Manager）；经验编译成工具（ExperienceCompiler）
- [2026-12-16](notes/2026-12-16.md)：选择性程序记忆（T²-Cache）；确定答案记忆（CertMem）
- [2026-12-17](notes/2026-12-17.md)：先证明更好，再保留改动（Onus）；一条告警，顺着修一整组被污染的记忆（MemSurgeon）
- [2026-12-18](notes/2026-12-18.md)：先标记失效，再择时清理上下文（Mark Now, Sweep Later / LazySweep）；压缩引发的自诱导活锁（Self-Induced Livelock）
- [2026-12-19](notes/2026-12-19.md)：给搜索结果标上符号，再按符号导航（SWElsp）；带证明的可消耗授权（CapProof）
- [2026-12-20](notes/2026-12-20.md)：保留技能的历史版本，并限定它适用的仓库（EvoGraph）；行动前先检查信息来源是否互相矛盾（SOIN）
- [2026-12-21](notes/2026-12-21.md)：执行前核对动作，纠正经验经筛选后再留下（DuoGate）；用小模型在三个节点监督工具调用（Argus）
- [2026-12-22](notes/2026-12-22.md)：按后果而不是按不确定度，决定工具动作要不要先交给兜底（TRIPWIRE）；让一个常驻 Agent 同时跑多件事，并暂存还能撤回的动作（O-Machine）
- [2026-12-23](notes/2026-12-23.md)：写入时就处理跨主题的记忆冲突（BeliefGraph）；用诱饵发现被劫持的 Agent（HoneyAgent）
- [2026-12-24](notes/2026-12-24.md)：拒绝动作时，顺便告诉它下一步怎么走（SteerGen）；先问几个类型化问题，再决定要不要读全文（Interrogate, Then Read / ITR）
- [2026-12-25](notes/2026-12-25.md)：把记忆留到最后一次尝试（Last-Place Memory）；记忆可以提供信息，但不能当作授权（Memory Is Not Permission）
- [2026-12-26](notes/2026-12-26.md)：把一个 token 的跨层 KV 压成共享的 2KB 编码（The 2KB Token）；删除之后，把残留拆成三类来查（Remnant）
- [2026-12-27](notes/2026-12-27.md)：只保护第一层的 key，其余 KV 继续用 FP8（KeepL0）；交接时写明主张的状态、范围和更新条件（JGHP）
- [2026-12-28](notes/2026-12-28.md)：按会话上次停顿，决定要不要把 KV 写进 DRAM（KV Revisit）；用一句自然语言需求，生成可执行的 Agent 评测（BenchSage）
- [2026-12-29](notes/2026-12-29.md)：按专家激活足迹，而不是按草稿 token 数，给 MoE 投机解码选树；让快判断模型在上下文外挑选技能，执行的 Agent 只负责做事（S1Skills）
- [2026-12-30](notes/2026-12-30.md)：多个不匹配同时悬而未决时，分别验证再一起提交（PEND）；扣掉重复运行本身的路线漂移，再比较工具调用轨迹（MISROUTE）
- [2026-12-31](notes/2026-12-31.md)：按批次里的序列长度，给 INT4 KV 解码分配并行（WaveFit）；同伴经验里，遮住依赖本地策略的动作再复用（FLEET）
- [2027-01-01](notes/2027-01-01.md)：按方向和步骤类型，分别选择注意力与专家之间的传输精度（Tangra）；审批前，先模拟提议和备选动作的后续后果（Forescape）
