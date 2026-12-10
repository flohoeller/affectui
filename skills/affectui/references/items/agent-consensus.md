# Agent Consensus (Pro)

Several agents answer the same question and you see where they agree – their lines swing over as they change their minds, and whoever still disagrees says why

- Page: https://www.affectui.com/components/agent-consensus
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-consensus.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-consensus-clean.json` (needs the Pro access key) – lands as `agent-consensus-clean.tsx`, import from `@/components/ui/agent-consensus-clean` – its docs: `agent-consensus-clean.md`
- Import: `@/components/ui/agent-consensus`

### When to use

- Several agents answer the same question – which database, which fix, which plan – and you want to see where they agree
- Debates over rounds: agents read each other and change their minds, and the board shows who moved where
- Decisions that need a majority: the answer most agents pick becomes the consensus, and whoever still disagrees says why

### When not to use

- One judge comparing answers two at a time – use Judge Bracket
- Several attempts at the same task with the best one picked – use Parallel Attempts
- One agent checking its own work round after round – use Self-Review Loop

### Usage

```tsx
import { AgentConsensus, type ConsensusVote } from "@/components/ui/agent-consensus";

const agents = [
  { id: "architect", name: "Architect" },
  { id: "cost", name: "Cost agent" },
  { id: "security", name: "Security agent" },
];

const options = [
  { id: "clickhouse", label: "ClickHouse", detail: "column store" },
  { id: "postgres", label: "Postgres + Timescale", detail: "self-hosted" },
];

// One vote per agent, its latest pick – leave option out while it is still thinking
const votes: ConsensusVote[] = [
  { agent: "architect", option: "clickhouse" },
  { agent: "cost", option: "clickhouse" },
  { agent: "security", option: "postgres", reason: "keeps customer events inside our own VPC" },
];

export function Decision() {
  return <AgentConsensus agents={agents} options={options} votes={votes} question="Which database for the analytics events?" />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agents | `ConsensusAgent[]` |  | { id, name, color? } – the agents on the left; without a color they take blue, purple, pink, orange and teal in turn |
| options | `ConsensusOption[]` |  | { id, label, detail?, icon? } – the answers on the right; detail is a few words on the right under the label, icon a small 14px icon before it |
| votes | `ConsensusVote[]` |  | { agent, option?, reason? } – one per agent, its latest pick; reason is shown when it disagrees with the consensus |
| quorum | `number` | `0.5` | The share of agents that must agree – more than this share makes a consensus |
| round | `number` |  | The round of the debate, shown in the status while it runs |
| question | `string` |  | What the agents answer, next to the title |
| title | `string` | `"Consensus"` | Shown on top |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Nothing to focus – the board is read, not operated; put actions like Accept next to it

### Accessibility

- A labelled region; the agents and the answers are lists, each agent read with its pick, each answer with its votes
- Where the vote stands – "Round 1 · 3 of 5 answered", "4 of 5 agree", "No consensus" – is announced politely when it changes
- The lines, ports and progress circle are decoration and hidden from screen readers
- The consensus is never color alone: its answer says "Consensus" in words and the dissent is written out

### Motion

- A new line draws in from its agent to the answer, with a soft spark at its tip; the vote's bar lands on the answer as the line arrives
- When an agent changes its mind, its old line pulls back into the agent while the new one draws out
- On a consensus the winning answer lifts onto white, the others step back and the lines that disagree turn dashed
- An agent still thinking twinkles; the progress circle fills as agents answer
- Nothing jumps: the card glides to its new height, the Consensus badge and the vote counts grow into place and the text beside them slides along; the dissent fades out before the card closes over it
- With prefers-reduced-motion everything simply appears

### Responsive

- Agents and answers keep fixed heights and are centered against each other, so nothing jumps while votes come in
- Narrower than 540px the lines step back: each agent says its pick in its row and the answers go under them
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass every agent's latest vote each time one changes – the component works out who moved and animates only that
- Leave option out while an agent is thinking; add reason to agents that may end up disagreeing
- A majority stands as soon as it is reached, even while others still think; votes for an unknown option or agent are ignored
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon
- The gray behind the agents is --ui-cns-layer, the answers sit on white; the consensus green is --ui-cns-green; the dissent takes its agent's color

### Requirements

- React 19

Related: judge-bracket, parallel-attempts, self-review-loop, agent-crew
