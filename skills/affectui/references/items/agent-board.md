# Agent Board (Pro)

Every agent you run, the projects they work on and what comes out of it on one board – a line for who worked where, and sign-offs waiting for you in red

- Page: https://www.affectui.com/components/agent-board
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-board.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-board-clean.json` (needs the Pro access key) – lands as `agent-board-clean.tsx`, import from `@/components/ui/agent-board-clean` – its docs: `agent-board-clean.md`
- Import: `@/components/ui/agent-board`

### When to use

- Showing every agent you run – Claude Code, Codex, your own bots – and which projects each of them is working on right now
- A live overview for a team with many agents: who touched which repo, inbox or board, and what came out of it
- Making sign-offs hard to miss: a project that waits for you turns red with a Review button

### When not to use

- Who started whom inside one run – use Agent Tree
- A list of background tasks to approve, retry or open one by one – use Agent Inbox
- One run that forks into sub-agents and joins back over time – use Agent Branches

### Usage

```tsx
import { AgentBoard, type BoardAgent, type BoardProject, type BoardOutput, type BoardUpdate } from "@/components/ui/agent-board";

const agents: BoardAgent[] = [
  { id: "claude", name: "Claude Code", logo: <ClaudeLogo />, tone: "orange" },
  { id: "codex", name: "Codex", logo: <OpenAILogo />, tone: "blue" },
];
const projects: BoardProject[] = [
  { id: "billing", name: "billing-api", source: { name: "GitHub", logo: <GitHubLogo /> } },
  { id: "support", name: "Support inbox", source: { name: "Intercom", logo: <IntercomLogo /> } },
];
const outputs: BoardOutput[] = [
  { id: "prs", name: "Pull requests", icon: <FolderLogo /> },
  { id: "replies", name: "Replies", icon: <FolderLogo /> },
];
const updates: BoardUpdate[] = [
  { id: "u1", agent: "codex", project: "billing", text: "Opened PR #598 – retry failed webhooks", output: "prs", ref: "#598" },
  { id: "u2", agent: "claude", project: "support", text: "Answered 14 billing tickets", output: "replies", ref: "#4812" },
];

export function Board() {
  return <AgentBoard agents={agents} projects={projects} outputs={outputs} updates={updates} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agents | `BoardAgent[]` |  | { id, name, logo?, tone?, status? } – the top row; without a logo an agent gets its pixel mark, tone colours its lines and sparks |
| projects | `BoardProject[]` |  | { id, name, source?, needs? } – the middle row; needs { agent?, text } turns it red with Needs you and Review |
| outputs | `BoardOutput[]` |  | { id, name, icon? } – the bottom row, what the work turns into; left out, the board has two rows |
| leads | `BoardLead[]` |  | { id, name, logo?, tone?, agents } – an optional row above the agents: who hands them work; a spark then starts at the lead |
| destinations | `BoardDestination[]` |  | { id, name, icon?, from } – an optional row below the outputs: where they end up; a spark then runs on into it |
| updates | `BoardUpdate[]` |  | { id, agent, project, text, output?, ref? } – oldest first; they draw the lines, fill the counts and the activity bars |
| onReview | `(project) => void` |  | A click on Review on a project that waits for you |
| onOpen | `({ kind, id }) => void` |  | A click or Enter on a card – kind is agent, project or output; set, the cards become buttons, e.g. to open a window with its details |
| highlight | `string \| null` |  | An agent's, project's or output's id – its lines and the cards they join stay, everything else fades back |
| onHighlight | `(id \| null) => void` |  | The pointer or the focus on a card; hand it back as highlight to trace a card's work on hover |
| title | `string` |  | A name for screen readers – "Agent board" by default |
| className | `string` |  | An extra class on the root |

### Accessibility

- The rows are lists named Agents, Projects and Outputs; every card is reachable with Tab
- Each card is named with what matters – "Claude Code: working, 4 updates", "billing-api, needs you: Sign off the Stripe v2 migration", "Pull requests: 3, latest #603"
- Review is a real button inside its project; with onOpen every card is a button too, opened with Enter or Space
- Each new update is announced – "Codex: Opened PR #604 in Design system"
- The lines, sparks and activity bars are decoration and hidden from screen readers
- A focus ring shows only for the keyboard

### Motion

- A new update runs as a spark with a fading tail along its line – into the project, behind its card and on into the output
- Where it lands, the last update blurs in, the count ticks up and a new bar grows into the activity strip
- The lines draw in once; an agent's dot turns green while it works
- With highlight the other cards and lines fade back in 200ms; the lines it keeps grow firmer
- Reduced motion lands every update at once, without sparks

### Responsive

- Fills its container's width, one column per card in each row
- Below 640px the lines step aside: the agents and outputs wrap two to a row, the projects stack
- Long names and updates end in … and show in full on hover
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Keep the rows about the same length – four or five cards each read best
- Give every update the output it made and a short ref ("#603", "ENG-212") – the output card shows the latest one
- Set needs only while a person really has to act, and clear it once they did

### Requirements

- React 19

Related: agent-tree, agent-inbox, agent-branches, agent-metro-map
