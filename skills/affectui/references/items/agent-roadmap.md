# Agent Roadmap (Pro)

What your agents work on over the coming weeks and months, as lanes on a calendar – progress in each bar and how much later work will land than planned

- Page: https://www.affectui.com/components/agent-roadmap
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-roadmap.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-roadmap-clean.json` (needs the Pro access key) – lands as `agent-roadmap-clean.tsx`, import from `@/components/ui/agent-roadmap-clean` – its docs: `agent-roadmap-clean.md`
- Import: `@/components/ui/agent-roadmap`

### When to use

- Showing what your agents work on over the coming weeks and months – long migrations, backfills, translations, reviews
- Seeing at a glance which work will land late and by how much, and which waits on you
- Planning work that depends on other work – thin lines show what waits on what

### When not to use

- One run's steps against the plan, minute by minute – use Plan vs Actual
- Agent tasks fitted into a week of usage-limited sessions – use Scheduled Runs
- The steps of a single trace with their timings – use Trace Waterfall

### Usage

```tsx
import { AgentRoadmap, type RoadmapLane } from "@/components/ui/agent-roadmap";

const lanes: RoadmapLane[] = [
  {
    id: "node22",
    name: "Migrate 1,284 repos to Node 22",
    agent: { id: "migrator", name: "Migrator" },
    start: "2026-03-02",
    target: "2026-05-15",
    projected: "2026-06-26",
    progress: 0.78,
    progressLabel: "1,002 of 1,284 repos",
    status: "Repo 1,003 – fixing 2 failing tests",
    working: true,
  },
  {
    id: "embed",
    name: "Backfill product embeddings",
    agent: { id: "indexer", name: "Indexer" },
    start: "2026-06-01",
    target: "2026-07-31",
    progress: 0.12,
    after: "node22",
  },
];

export function Roadmap() {
  return <AgentRoadmap lanes={lanes} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | On the gray tray above the calendar, with a short summary of how many lanes run late or need you – "Roadmap" when left out |
| lanes | `RoadmapLane[]` |  | { id, name, agent, start, target, progress, projected?, progressLabel?, history?, health?, status?, working?, needs?, after?, milestones?, icon? } – one lane per piece of work, top to bottom |
| agent | `{ id: string; name: string; color?: string }` |  | The agent that carries a lane – its pixel mark is drawn from its id, in its color |
| start / target / projected | `string` |  | Dates as YYYY-MM-DD; a projected date after the target draws the pink dashed tail |
| progress | `number` |  | How much is done, 0 to 1 – the fill in the bar and the percentage in the card |
| history | `number[]` |  | How much was done at the end of each week since start, 0 to 1 – with two or more, the card shows a small chart of the pace and where it lands |
| health | `"on-track" \| "at-risk" \| "off-track" \| "waiting" \| "done"` |  | How it's going – worked out from progress, target and projected when left out |
| after | `string \| string[]` |  | The lane or lanes this one waits on – a line runs from each one's end into this lane's start |
| from / to | `string` |  | The first and last day shown – a week around all lanes when left out |
| today | `string` |  | Where the blue line is – the real today when left out |
| grid | `number` |  | In a day view, a faint dashed line every this many days – none right next to a month line. Off when left out |
| onAction | `(lane: RoadmapLane) => void` |  | The button next to what needs you, in a lane's card |
| onOpen | `(lane: RoadmapLane) => void` |  | A click on a lane – it also opens the lane's card |
| className | `string` |  | An extra class on the root |

### Keyboard

- Tab: Into the lanes, then the button in an open card
- ↑ / ↓: The lane above or below – an open card follows
- Home / End: The first or last lane
- Enter / Space: Open the lane's card, or close it
- Esc: Close the card

### Accessibility

- Every lane is a button; its label says its name, how it's going, how much is done, the agent, the target and how late it will be
- Focusing a lane scrolls its start into view; Enter opens its card, Esc closes it and returns focus to the lane
- A focus ring shows only for the keyboard
- Time reads left to right in any page; names keep their own direction

### Motion

- The bars grow in from their start one after another, the names and milestones follow, then the curves draw
- On work an agent is doing right now, a light runs along what's done, its leading edge glows and the agent's mark twinkles
- Clicking a lane fades the others and opens its card; reduced motion shows everything at once

### Responsive

- Fills its container's width and scrolls sideways, opening on today; a soft fade on the side with more
- Up to eight weeks show every day, longer spans weeks with the months above
- Long names end in …; the card stays inside the component
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give every lane a projected date from the agent's real pace – that's what makes late work visible
- Keep names short enough to read above the bar – the card has room for the rest
- Use needs only for something a person really has to do; it turns the lane's badge to Needs you

### Requirements

- React 19

Related: plan-vs-actual, scheduled-runs, trace-waterfall, agent-fleet
