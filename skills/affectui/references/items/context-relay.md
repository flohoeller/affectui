# Context Relay (Pro)

An agent working through its task queue until its context window runs full, then handing the rest to a fresh instance with a short handoff note

- Page: https://www.affectui.com/components/context-relay
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/context-relay.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/context-relay-clean.json` (needs the Pro access key) – lands as `context-relay-clean.tsx`, import from `@/components/ui/context-relay-clean` – its docs: `context-relay-clean.md`
- Import: `@/components/ui/context-relay`

### When to use

- A long agent job that outgrows one context window and goes on in a fresh instance
- Showing when and why an agent starts over: its context bar fills, it writes a handoff note and passes the open tasks on
- Live: tasks get done, the context fills, and the handoff happens while you watch

### When not to use

- Squeezing the context of one run – use Context Compaction
- One context window and what fills it – use Context Window
- A task passed between different agents – use Agent Handoff
- Requests sorted to the agent that fits – use Agent Router

### Usage

```tsx
import { ContextRelay, type RelayInstance, type RelayTask, type RelayHandoff } from "@/components/ui/context-relay";

const instances: RelayInstance[] = [
  { id: "r1", name: "Researcher #1", model: "Claude Sonnet", status: "retired", activity: "Context full – handed off", used: 174_000, limit: 200_000 },
  { id: "r2", name: "Researcher #2", model: "Claude Sonnet", status: "working", activity: "Comparing seat prices", used: 9_000, limit: 200_000 },
];

const tasks: RelayTask[] = [
  { id: "t1", title: "Read Notion's pricing page", source: "notion.com/pricing", kind: "web", tokens: 18_000, tags: ["Pricing"], owner: "r1", status: "done" },
  { id: "t2", title: "Summarize 14 G2 reviews", source: "g2.com · 14 pages", kind: "reviews", tokens: 31_000, owner: "r1", status: "done" },
  { id: "t3", title: "Compare seat prices", source: "From the notes", kind: "table", tokens: 22_000, owner: "r2", status: "working" },
  { id: "t4", title: "Write the summary for Mia", source: "report.md", kind: "file", tokens: 12_000, owner: "r2", status: "queued" },
];

const handoffs: RelayHandoff[] = [
  { from: "r1", to: "r2", tokens: 3_100, summary: "Notion $10–15/seat, G2: pricing clear, SSO only on top plans. Next: compare seats." },
];

export function Report() {
  return <ContextRelay title="Competitor report" instances={instances} tasks={tasks} handoffs={handoffs} slots={2} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| instances | `RelayInstance[]` |  | The instances, one lane each, left to right – { id, name, model?, modelLogo?, status?, activity?, used, limit, color? } |
| status | `"working" \| "handing-off" \| "retired" \| "idle" \| "done"` |  | Per instance – working twinkles its mark and shimmers its line; handing-off turns the line to the next lane blue and runs a light along it; retired fades the card |
| used / limit | `number / number` |  | Per instance – tokens in its context window and the window's size; the bar turns orange from warnAt and red from 95% |
| tasks | `RelayTask[]` |  | { id, title, source?, kind?, icon?, tokens?, tags?, owner, status } – each sits in its owner's task queue; change owner and it slides across |
| kind / icon | `"web" \| "file" \| "reviews" \| "table" \| ReactNode` |  | Per task – the icon before its source; icon puts your own there, e.g. a company logo |
| tags | `(string \| { label, color? })[]` |  | Per task – up to two small tags on its card, gray or tinted with their own color |
| handoffs | `RelayHandoff[]` |  | { from, to, summary, tokens? } – the note lands on top of the new instance's queue, in one line |
| slots | `number` |  | How many lanes to keep room for – empty ones show a gray slot for the next instance |
| warnAt | `number` |  | Where the context bar turns orange, 0–1 – 0.8 by default, marked on the bar |
| title | `string` |  | The component's name for screen readers |
| className | `string` |  | Extra class on the root – set the color variables on it |

### Accessibility

- Every instance card reads its name, model, status and context – "Researcher #1, Claude Sonnet: Retired, context 174k of 200k"
- Each task queue is a list, named after its instance
- A polite live region says when one instance hands off to the next
- The line, the light and the sliding tasks are decoration – everything they show is in the cards
- Nothing in it takes focus, so it adds no stops to the keyboard

### Motion

- The context bar fills as tasks get done and turns orange past the warning mark
- Before the handoff the line to the next lane waits in gray; when it starts the blue draws in from the old instance, the end dot and the tag follow, and a light runs along it
- The handoff note drops onto the new queue; the open tasks lift, arc across and land in the new lane one after another
- With prefers-reduced-motion everything changes at once and the light stays off

### Responsive

- Wide: the instances side by side, each card on top of its task queue; the queues keep one height and fade out at the bottom
- Narrow (under 520px): one lane under the other, joined by a vertical line
- Every card keeps its rows – a long title, source or note ends in … with the full text on hover
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give instances and tasks stable ids – the slide tracks tasks by id and owner
- Hand off by changing the open tasks' owner and adding a handoff in the same update
- Keep the old instance in the list as retired – the line and the note need it
- Set slots to the number of lanes you expect, so the layout does not jump when the next instance starts

### Requirements

- React 19

Related: context-compaction, context-window, agent-handoff, agent-router
