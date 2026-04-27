# cc-evil-mode source materials

This file records the kinds of source material used to shape cc-evil-mode's Agent Teams-first coordination protocol.

## Official Claude Code documentation

- Claude Code Agent Teams: https://code.claude.com/docs/en/agent-teams
  - Used for TeamCreate, shared TaskList, SendMessage, idle notifications, teammate shutdown, hooks, permissions, and team cleanup semantics.
- Claude Code Sub-agents: https://code.claude.com/docs/en/sub-agents
  - Used for context isolation, tool allowlists, model selection, and the boundary between subagent batch delegation and Agent Teams collaboration.

## External coordination references

- Coordinator mode / multi-agent orchestration: https://github.com/lintsinghua/claude-code-book/blob/main/%E7%AC%AC%E4%B8%89%E9%83%A8%E5%88%86-%E9%AB%98%E7%BA%A7%E6%A8%A1%E5%BC%8F%E7%AF%87/10-%E5%8D%8F%E8%B0%83%E5%99%A8%E6%A8%A1%E5%BC%8F-%E5%A4%9A%E6%99%BA%E8%83%BD%E4%BD%93%E7%BC%96%E6%8E%92.md
  - Used for coordinator/worker role separation and research → synthesis → implementation → verification flow.
- Swarm mode deep dive: https://github.com/Wechat-ggGitHub/claude-code-deep-dive/blob/main/23-%E5%8D%8F%E8%B0%83%E5%99%A8%E4%B8%8ESwarm%E6%A8%A1%E5%BC%8F.md
  - Used for shared-state collaboration ideas, task decomposition, and failure containment guidance.
- Collaboration guide: https://yeasy.gitbook.io/claude_guide/di-san-bu-fen-jin-jie-pian/08_agent/8.5_collaboration
  - Used for collaboration patterns, role handoffs, and human escalation boundaries.

## Implementation notes

This skill was also shaped by direct inspection of Claude Code behavior, tool semantics, and coordination patterns available at the time it was written. The public shareable version intentionally omits local source trees, private research paths, and environment-specific notes.

## Design conclusions imported into cc-evil-mode

- TaskList is the source of truth for team coordination.
- Structured protocol beats natural-language-only coordination.
- Idle is an available state, not an error.
- Shutdown is a request/approval protocol, not immediate deletion.
- Critical peer DM conclusions must be synchronized to the lead or shared task state.
- Permission and plan approval should be centralized through the lead.
- Worker failure must leave a recovery path for owned tasks.
