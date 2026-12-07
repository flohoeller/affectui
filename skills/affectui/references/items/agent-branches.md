# Agent Branches (Pro)

One agent run that forks into sub-agents and joins back, drawn like a git graph – lanes curve out in their own colour, work runs in parallel, the lead waits at the join

- Page: https://www.affectui.com/components/agent-branches
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-branches.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-branches-clean.json` (needs the Pro access key) – lands as `agent-branches-clean.tsx`, import from `@/components/ui/agent-branches-clean` – its docs: `agent-branches-clean.md`
- Import: `@/components/ui/agent-branches`

### When to use

- Showing an agent that splits its work across sub-agents, runs them in parallel and waits for them to come back
- Making the cost of waiting visible: the lead's dashed line until the slowest sub-agent is back
- Showing why sub-agents keep the lead's context small – they read the bulk and hand back short summaries

### When not to use

- A fixed set of agents working side by side, each on its own lane – use Agent Lanes
- A task passed from one agent to the next like a baton – use Handoff Relay
- Where the time and money of one run go, call by call – use Trace Waterfall

### Usage

```tsx
import { AgentBranches, type BranchAgent, type BranchTask } from "@/components/ui/agent-branches";

const agents: BranchAgent[] = [
  { id: "lead", name: "Report lead" },
  { id: "market", name: "Market research", parent: "lead", start: 6.5, summary: 2400 },
  { id: "rivals", name: "Competitors", parent: "lead", start: 6.5, summary: 3100 },
];

const tasks: BranchTask[] = [
  { id: "t1", agent: "lead", label: "Plan", start: 0, end: 6, tokens: 4000 },
  { id: "t2", agent: "market", label: "Read 12 sources", start: 8, end: 22, tokens: 96000 },
  { id: "t3", agent: "rivals", label: "Compare pricing", start: 8, end: 28, tokens: 54000 },
  { id: "t4", agent: "lead", label: "Write the draft", start: 31, end: 42, tokens: 14000 },
];

export function Run() {
  return <AgentBranches title="Q4 market report" agents={agents} tasks={tasks} duration={44} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | The run's name, in the bar |
| agents | `BranchAgent[]` |  | { id, name, parent?, start?, end?, tone?, base?, summary? } – the one without a parent is the lead |
| tasks | `BranchTask[]` |  | { id, agent, label, start, end, failed?, tool?, tokens? } – seconds into the run |
| duration | `number` |  | The run's length in seconds – the end of the last task when left out |
| window | `number` |  | How many seconds the card shows – three quarters of the run by default |
| startAt | `number` |  | Where it opens – halfway into the first fork by default, so the lanes are full from the start |
| contextLimit | `number` |  | Every agent's context window in tokens – 200k by default |
| speed | `number` |  | How much faster than real time it plays – 4 by default |
| onTime | `(seconds: number) => void` |  | Where the run is, as the clock moves – to follow along elsewhere on the page, like a list of its steps |
| autoPlay | `boolean` |  | Plays the run again and again, the window sliding with it – on by default; reduced motion keeps it still |
| className | `string` |  | An extra class on the root |

### Accessibility

- Every agent's name is a button – focusing it lights its branch like pointing at it, and its label says whether it's working or done
- Tab goes Pause, the lead, then the sub-agents of the run playing now; those of the run sliding out are left out
- Each context bar is labelled with its tokens and its window, and says when it's over
- When all of a fork's sub-agents are back, and when a run is done, it's announced
- A focus ring shows only for the keyboard

### Motion

- The window slides with the clock: now on the right edge, the past moving left and fading out there; the run plays again and again
- At a fork, lines step down from the parent with rounded corners and a spark runs into each new lane; at the join they step back up with a spark, all at once
- The running task grows into now and shimmers, the agent's mark twinkles, the context bars fill as it reads
- Reduced motion keeps it still, without sparks or shimmer
- The classic style puts it all in one soft gray tray – the bar on top, the lanes on a white card, the context bars below – with pill-shaped tags and firmer type; the same behavior as the clean one

### Responsive

- Fills its container's width; lanes are reused once free, so the card is only as tall as the most agents at once
- Below 560px only the agents' marks and the coloured blocks stay on the lanes, and the context bars stack in one column
- Long names and tasks end in …; tokens read 2k, 119k or 1.3M
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give sub-agents of one fork the same parent and start; leave end out to use the end of their last task
- Put the tokens each task reads on it and a short summary on each sub-agent – the lead's bar should stay small
- Keep task labels short – a block is only as wide as the time it took

### Requirements

- React 19

Related: agent-lanes, handoff-relay, trace-waterfall, agent-metro-map
