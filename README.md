## Agentic Coding PRINCIPLES

The principles are grouped into three ascending levels of sophistication: Fundamental, Intermediate (Scaling & Architecture), and Advanced (Strategic).

### Level 1: Fundamental Principles (Mindset and Basic Interaction)

| Principle | Summary |
| :--- | :--- |
| **Focus on Return on Investment (ROI)** | Engineering efficiency should be viewed as an ROI question, not merely a cost question. Because engineers are expensive, making an engineer 50% to 70% more productive is highly valuable. Agentic tools save massive amounts of time, often 30 to 50 hours of engineering work per month, justifying the token costs. |
| **Master Tools Fundamentally** | Vibe coders use tools blindly, but great GenAI engineers know exactly what their tools are doing on a fundamental level. By understanding the exact tool definitions, engineers can leverage tools like Claude Code in new and powerful ways. Investing time to master tools pays back massively, especially with agentic systems that multiply impact. |
| **Master the Big Three** | Focus on the core components of generative AI engineering: Context, Model, and Prompt. These elements are the fundamental principles of AI coding, and understanding their interplay allows engineers to adapt regardless of tool or model changes. |
| **Start Simple (Ad Hoc Prompt)** | Always begin a new problem with an ad hoc prompt to understand the initial path to the solution. This "do things that don't scale" approach helps engineers understand the problem before attempting complex solutions or automation. |
| **Elevate Prompt as Knowledge Unit** | The prompt has transitioned into the new fundamental unit of knowledge work. A well-crafted agentic prompt acts as a force multiplier, capable of generating significant productive work and exponential returns on time investment. |
| **Automate Repeat Patterns** | Use the "rule of three": if you perform a task three times, codify it immediately. Create a reusable prompt (custom slash command) to capture and automate these patterns, maximizing value for time spent (Pareto efficiency). |
| **Maintain Consistent Prompt Formats** | Consistency is the greatest weapon against confusion for the engineer, the team, and the agent. Use consistent prompt structures and formatting to make reusable prompts easier to read, update (CRUD), and execute repeatedly at light speed. |
| **Structure Prompts Logically (I-W-O)** | A great way to build reusable agentic prompts is to follow the consistent three-step pattern: Input, Workflow, and Output. The input and output sections are specifically valuable for communicating clarity to the team, while the workflow defines the agent's actions. |

### Level 2: Intermediate Principles (Scaling and Architecture)

| Principle | Summary |
| :--- | :--- |
| **Scale Solutions Incrementally** | Complexity should be earned, not assumed; scale up only when needed. Start simple, solve the immediate problem, recognize repeat patterns, and then scale incrementally (Ad hoc $\rightarrow$ Reusable $\rightarrow$ Sub-agents $\rightarrow$ MCP). Avoid jumping to complex solutions prematurely. |
| **Specialize and Parallelize with Sub-agents** | Sub-agents should primarily be used when a task requires specialization and parallel execution. This pattern allows the primary agent to delegate demanding work, isolating the context window and maximizing performance by launching tasks concurrently. |
| **MCP Servers as Interface Layer** | Model Context Protocol (MCP) servers function as a dedicated interface layer for agents, enabling access to deterministic code, APIs, CLIs, or proprietary services. This pattern provides a single, controllable, and customizable integration point for all agents. |
| **Create Custom Domain Agents** | While out-of-the-box agents are useful, achieving maximum impact (top 1% output) requires building custom agents specialized for your domain, specific problems, and unique edge cases. Custom agents allow for complete control over the system prompt and tools. |
| **Implement Full Development Lifecycle** | Agentic coding is a superset of AI coding, encompassing the entire development life cycle: planning, design, building, testing, and sometimes shipping. Engineers must focus on creating comprehensive plans (great planning is great prompting) that trigger the full agentic workflow. |
| **Target Stakeholder Trifecta** | Every prompt must be engineered with consideration for three audiences: You (the engineer), your team, and your agents. This mindset shift ensures prompts are clear, reusable, and effective for high-scale agentic operations. |

### Level 3: Advanced Principles (Strategic and Orchestration)

| Principle | Summary |
| :--- | :--- |
| **Reduce and Delegate Context (R&D)** | Effective context management relies exclusively on two techniques: Reducing unnecessary context entering the agent and Delegating context/work to isolated sub-agents or background primary agents. This approach is mandatory for respecting the context window's hard limits. |
| **Use Dynamic Context Priming** | Prefer context priming—using a dedicated reusable prompt to set up the agent's initial context for a specific task—over relying on large, static memory files (like an overloaded `claude.md`). Priming ensures the agent's context is focused and controllable. |
| **Monitor Multi-Agent Systems** | As compute scales and multi-agent systems become pervasive, observability is everything. Use tools (like Claude Code hooks) to create a trace and event stream, allowing engineers to track, understand, steer, correct, and control multiple agents operating in parallel. |
| **Maximize AI Compute Utilization** | Always ask, "How can I use more compute?" (Compute Maxing). This requires building always-on, 24/7 agent systems and integrating AI across all engineering workflows to unlock true exponential leverage and asymmetric returns. |
| **Employ Meta-Agent Orchestration** | The most advanced strategy is to "build the system that builds the system". This involves creating higher-order meta-agents that generate, orchestrate, and manage specialized agents or complex application code on your behalf. |

---

## Agentic Coding TIPS (35 Tips)

These tips cover actionable advice for cost optimization, prompt engineering, context management, and architectural practices.

### Cost & Efficiency Tips

1.  Run `npx CC usage latest since beginning of this month` to see a detailed, day-by-day breakdown of token usage and true cost/value derived from Claude Code.
2.  Use cheaper, faster models (e.g., Anthropic Haiku or GPT Mini/Nano) for simpler tasks like summarization, file movement, or quick analysis to manage costs and rate limits.
3.  Specify the information dense keyword "think hard" or "ultra think" in prompts to activate the model's higher reasoning capabilities, enhancing performance even in top-tier models.
4.  Diversify agentic coding tools and models to prevent over-reliance on a single provider and mitigate the impact of rate limits.
5.  Turn off the `autocompact` feature in Claude Code configuration if context space is critical, as it reserves a significant portion (e.g., 22%) of the context window.

### Prompt Engineering & Execution Tips

6.  Write comprehensive plans or specification prompts upfront; great planning is great prompting and maximizes the agent's one-shot effectiveness.
7.  Use Information Dense Keywords (IDKs) and mirror keywords (like `mirror` or `important:`) to clearly communicate specific instructions and references to the agent.
8.  In prompts, use the ellipsis pattern (`...`) to instruct the AI assistant to continue or fill in an established pattern.
9.  Implement version control for reusable prompts so they can be iterated and improved at light speed.
10. Use variables (both static, defined within the prompt, and dynamic, passed as arguments) to create flexible prompts that reference information consistently throughout the workflow.
11. Embed flow control and conditional logic (e.g., "if X, stop immediately," or loops) directly into natural language prompts.
12. Design system prompts for custom agents concisely, specifying the agent's purpose, allowed tools, and desired output format.
13. When designing prompt output, use XML tags or specific headers to provide additional structure for the agent to follow.
14. When delegating work, the primary agent should explicitly instruct the sub-agent on how to structure its response, ensuring information flows correctly back to the primary agent.
15. Use custom slash commands (reusable prompts) inside other custom slash commands to chain agentic prompts and create composite workflows.

### Context & Data Management Tips

16. Use tools like `repo mix` to collapse an entire codebase into a single, dense file to be consumed efficiently as context by AI tools.
17. Be precise and focused; do not give the agent access to unnecessary files or the entire codebase, as too much context is as detrimental as too little.
18. Minimize the usage of autoloading memory files (like `claude.md`), reducing them to only the absolute universal essentials required 100% of the time.
19. Explicitly reference and load MCP servers only when needed, rather than using a default, always-loaded configuration file, which saves thousands of tokens.
20. For large or complex codebases, incorporate three essential agentic directories: `AI docs` (for persistent knowledge), `specs` (for plans), and `.claude` (for reusable prompts).
21. Store third-party API documentation, custom patterns, and integration details in the `AI docs` directory, which acts as a persistent knowledge repository for agents.

### Agent Workflow & Architecture Tips

22. Build specialized `context priming prompt` slash commands for different areas of focus (e.g., `prime-bug`, `prime-feature`) to efficiently set up the agent's initial context.
23. When building MCP servers, prioritize creating prompts—which act as end-to-end recipes or agentic workflows—over just building simple tools.
24. For tasks requiring specialization or web scraping, use sub-agents to delegate the context and token consumption away from the primary agent's context window.
25. Utilize the Claude Code SDK to build custom agents, gaining bare-metal control over the agent's system prompt, model, and tools.
26. When packaging agents, use Vertical Slice or Atomic Composable architectures, as they allow for easy context priming of feature-specific chunks.
27. Deploy a full development life cycle prompt chain (Scout, Plan, Build) to delegate file searching and contextual work away from the core planning agent.
28. Build self-correcting systems by defining explicit closed-loop validation steps in the plan, such as instructing the agent to run `pytest` after implementation.
29. Use the highest level of AI composition possible for frequent or high-priority tasks, pushing the solution up the chain (Prompt $\rightarrow$ Agent $\rightarrow$ Assistant $\rightarrow$ Agentic System).
30. Delegate long-running or complex tasks to background agents, utilizing patterns like the `/background` command to push work out of the human-in-the-loop workflow.
31. When creating a new sub-agent, its description is the most crucial variable; use it to instruct the primary agent on exactly when and how to call the sub-agent.
32. Use Agent Developer Workflows (ADWs) or "agentic drop zones"—reactive directories that kick off specialized agents upon file creation/modification—to automate repeat file-based tasks.

### Advanced & Strategic Tips

33. Use a Higher Order Prompt (HOP) to pass in a Lower Order Prompt (LOP) as data, enabling multi-model evaluation and complex prompt orchestration.
34. Employ small, fast models (like Haiku) to generate event summaries for multi-agent observability systems, keeping monitoring costs minimal while tracking thousands of events.
35. Recognize that the flow of information is critical: the primary agent prompts the sub-agent, and the sub-agent reports back to the primary agent (not directly to the user).