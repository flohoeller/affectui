# Blocked on You (Pro)

Where your agents waited on you today – lanes of their work with every wait for your approval as a pink stretch that grows until you answer

- Page: https://www.affectui.com/components/blocked-on-you
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/blocked-on-you.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/blocked-on-you-clean.json` (needs the Pro access key) – lands as `blocked-on-you-clean.tsx`, import from `@/components/ui/blocked-on-you-clean` – its docs: `blocked-on-you-clean.md`
- Import: `@/components/ui/blocked-on-you`

### When to use

- Agents that stop for a person – approvals, reviews, answers – and you want to see how much of their day went to waiting on you
- A team view of human-in-the-loop work: who is blocked right now, for how long, and on what
- Daily or weekly reviews of where approvals slowed the agents down, to decide what to let them do on their own

### When not to use

- A live view of what each agent is doing right now, waits included – use Agent Lanes
- One approval to answer in place, without the timeline – use Approval Card or Approval Gates
- A plan of the coming weeks – use Agent Roadmap

### Usage

```tsx
import { BlockedOnYou, type BlockedSpan } from "@/components/ui/blocked-on-you";

const agents = [
  { id: "research", name: "Research agent" },
  { id: "deploy", name: "Deploy agent" },
];

// Work and waits, each with a start – leave end out while it still runs or waits
const spans: BlockedSpan[] = [
  { id: "r1", agent: "research", kind: "work", title: "Market scan", start: new Date("2026-12-11T09:00"), end: new Date("2026-12-11T09:38") },
  { id: "r2", agent: "research", kind: "wait", title: "Pick sources", ask: "Which three of the eight sources should the brief rely on?", start: new Date("2026-12-11T09:38") },
  { id: "d1", agent: "deploy", kind: "wait", title: "Approve prod deploy", ask: "Deploy v2.4 to production?", start: new Date("2026-12-11T09:45") },
];

export function Waiting() {
  return <BlockedOnYou agents={agents} spans={spans} onResolve={(s) => approve(s.id)} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agents | `BlockedAgent[]` |  | { id, name, color? } – one lane each; without a color they take blue, purple, teal, orange, slate and green in turn – pink stays for the waits |
| spans | `BlockedSpan[]` |  | { id, agent, kind: "work" | "wait", title, start, end?, ask? } – work and waits on the lanes; no end while it runs or waits; ask is the full question shown when a wait is opened |
| onResolve | `(span) => void` |  | Called with an open wait when you approve it – set its end to close it. Without it the opened card shows no buttons |
| now | `number \| Date` |  | A clock you control, e.g. a faster one for a demo – without it the timeline follows real time |
| from | `number \| Date` |  | Where the timeline starts – default the earliest span |
| to | `number \| Date` |  | Where it ends – default a little after now |
| formatTime | `(t: number) => string` | `24h "9:30"` | The times on the axis and in the opened card |
| title | `string` | `"Blocked on you"` | Shown on top |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves through the waits – the work bars are read, not operated
- Enter / Space: Opens a wait's card – Approve has the focus when it is still open
- Escape: Closes the card and puts the focus back on its wait

### Accessibility

- A labelled region; the agents are a list, every wait a button read with its agent, how long and what it is about
- How many wait right now is in a polite status on top
- The opened wait is a labelled dialog next to its button, with Asked, Waited and Answered written out
- A wait is never pink alone: it is hatched, says its time and its card says Waiting or Resolved in words

### Motion

- A wait still open grows into now: its hatching marches, its edge glows and its time counts up
- Running work shimmers with a light sweep and a soft glow at its edge; the agent's mark twinkles
- New work and waits grow in from their start; approving closes the wait where it stands and the next bar grows out of it
- With prefers-reduced-motion everything simply appears

### Responsive

- Lanes keep a fixed height, so nothing jumps while waits open and close; short bars show only their time, or nothing
- Narrower than 560px only the agents' marks stay on the left, the bars drop their titles and the card takes the lanes' full width
- The axis thins its times to what fits and steps aside for the Now pill
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass every span each time something changes – start, and end once it is done; the component works out what is new and animates only that
- Waits need a short title for the bar and an ask for the card; give spans stable ids
- Spans of an unknown agent, without a valid start or starting after now are left out; an end after now is cut at now
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon
- The wait pink is --ui-bly-wait; work takes the agent's color as a light tint

### Requirements

- React 19

Related: agent-lanes, approval-gates, approval-card, trace-waterfall
