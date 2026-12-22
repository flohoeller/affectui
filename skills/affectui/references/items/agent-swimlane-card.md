# Agent Swimlane Card (Pro)

A task several agents pass between them as a two-line card that unfolds into live swimlanes, with every handoff drawn from lane to lane and back to the orchestrator

- Page: https://www.affectui.com/components/agent-swimlane-card
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-swimlane-card.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-swimlane-card-clean.json` (needs the Pro access key) – lands as `agent-swimlane-card-clean.tsx`, import from `@/components/ui/agent-swimlane-card-clean` – its docs: `agent-swimlane-card-clean.md`
- Import: `@/components/ui/agent-swimlane-card`

### When to use

- A task that moves between agents – an orchestrator plans, hands over and gets the work back – shown as a small card in a list, a board or a side panel
- Showing who is on it right now, who works at the same time and what comes next
- When the details should stay out of the way until someone wants them: one click unfolds the lanes

### When not to use

- A list of subtasks without times – use Agent Task Card
- Every agent of a workspace over the last half hour, with approvals – use Agent Lanes
- A process with branches and approval steps – use Handoff Swimlanes

### Usage

```tsx
import { AgentSwimlaneCard, type LaneAgent, type LaneStep } from "@/components/ui/agent-swimlane-card";

const agents: LaneAgent[] = [
  { id: "orchestrator", name: "Orchestrator" },
  { id: "builder", name: "Builder" },
  { id: "reviewer", name: "Reviewer" },
];

// Times are seconds into the run
const steps: LaneStep[] = [
  { id: "plan", agent: "orchestrator", label: "Plan issue", start: 0, end: 6 },
  { id: "build", agent: "builder", label: "Build pricing page", start: 7, end: 18, from: "plan" },
  { id: "review", agent: "reviewer", label: "Compare design", start: 12, end: 21, from: "build" },
  { id: "ship", agent: "orchestrator", label: "Ship preview", start: 23, end: 30, from: ["build", "review"] },
];

export function PricingTask({ secondsIn, running }: { secondsIn: number; running: boolean }) {
  return <AgentSwimlaneCard title="Pricing Page" agents={agents} steps={steps} time={secondsIn} running={running} priority="urgent" />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | The task – the first line of the card, the same folded and open |
| icon | `ReactNode` |  | The task's glyph – a filled hexagon by default |
| color | `string` |  | The glyph's color, on a soft square of the same color – blue by default |
| agents | `LaneAgent[]` |  | { id, name, color? } – one lane each, top to bottom, the orchestrator first; the pixel mark comes from the id, the color from a palette unless you set it |
| steps | `LaneStep[]` |  | { id, agent, label, start, end?, icon?, from? } – one bar each, in seconds into the run; without an end it grows with the clock |
| from | `string \| string[]` |  | On a step: the id of the step, or steps, that hand over to it – each draws a line and counts as a handoff |
| time | `number` | `0` | How far into the run it is, in seconds – also the Runtime |
| running | `boolean` | `false` | The card counts on from time by itself |
| progress | `number` |  | 0–1 – without it the bar shows how much of the planned work is behind "now" |
| span | `number` | `18` | How many seconds the lanes show at full width – a narrower card shows less time, not smaller bars |
| priority | `"urgent" \| "high" \| "medium" \| "low"` | `"medium"` | Signal bars in its color and its name |
| menu | `{ id, label, danger?, onSelect? }[]` |  | What the ⋯ button offers – without it there is no ⋯ button |
| open / defaultOpen | `boolean` |  | Shown open – controlled or uncontrolled |
| onOpenChange | `(open) => void` |  | The card was opened or folded – by a click, the title or Escape |
| className | `string` |  | An extra class on the root |

### Accessibility

- The folded card is one button with aria-expanded; its name says the task, how far it is in %, who is on it with what, the runtime, the priority and "Show the lanes"
- Open, the title is the button that folds it again; Escape inside the card folds it too, and focus stays on the toggle
- The lanes are also there as a list for screen readers: agent, step, its state and who handed it over
- Each agent's mark is a button that can be focused, so its name comes up by keyboard as well as on hover
- ⋯ opens a real menu: arrows move, Enter picks, Escape closes and gives focus back to ⋯
- Colors only add to the words; a focus ring shows only for the keyboard

### Motion

- Unfolding is one shared morph: the first line stays exactly where it is, the clock flies to its row and each agent's mark to its lane, the rest blurs in; folding runs it backwards
- The whole plan is there from the start in gray; bars fill in their agent's color up to the "now" line
- At a handoff the gray line between two lanes draws itself in blue
- "Now" moves in, comes to rest and the lanes slide by under it; at the end of the plan they come to rest softly
- A label stays in sight while its bar slides out on the left
- When the run starts over, the lanes fade in anew instead of racing back
- Reduced motion: no morph, no sheen, no gliding – the lanes move on in small steps

### Responsive

- Full width up to 380px; narrow cards show less time at the same size
- Below 320px the four values lose their icons, below 250px the progress bar goes and the % stays
- Long titles, names and labels end in …
- Mirrors in RTL, time still runs left to right
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Put the orchestrator first and give every step the id of the agent who does it
- Set from on each step that got its work from another one – also on the last one, where the work comes back
- Leave about a second (or a few percent of span) between a step and the one it hands to, so the line has room; an overlap leaves from the bar's edge
- One step at a time per agent – two at once in the same lane lie on top of each other
- Set span so that two or three steps fit: 18 for a run of half a minute, 1200 for one of an hour
- Keep labels to two or three words

### Requirements

- React 19

Related: agent-task-card, agent-lanes, handoff-swimlanes, handoff-relay
