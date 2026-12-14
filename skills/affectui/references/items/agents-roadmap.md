# Agent / Roadmap (Pro)

What your agents work on over the coming weeks, day by day – what lands when, what's late, what waits on you or on other work, filtered by state or agent

- Page: https://www.affectui.com/screens/agents-roadmap
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/agents-roadmap.json` (needs the Pro access key)
- Import: `@/components/ui/agents-roadmap`

### When to use

- A team of agents with work that takes days rather than minutes – big batches held back by rate limits, work that waits on a person's review, work that waits on other work – and you want to see what lands when, what's late and what waits on what
- Six weeks on one page, day by day: last week's finished work on the left, what runs now around today, what comes next on the right – the filter at the top right narrows it to states (on track, at risk, off track, needs you, done) or to agents

### When not to use

- Every run of the last hours, minute by minute – use Agent / Executions
- One run step by step – use Run Detail or Agent / Step Inspector

### Usage

```tsx
import { AgentsRoadmapScreen } from "@/components/ui/agents-roadmap";

export default function Page() {
  return (
    <AgentsRoadmapScreen
      lanes={plan.lanes}
      from="2026-05-25"
      to="2026-07-05"
      onOpen={(lane) => analytics.track("lane_open", lane.id)}
      onAction={(lane) => approvals.open(lane.id)}
      onNavigate={(label) => router.push(routes[label])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| lanes | `RoadmapLane[]` |  | The work on the roadmap – Agent Roadmap's lanes: name, icon, agent, start, target, projected, progress, what it waits on |
| from | `string` | `"2026-05-25"` | The first day the roadmap shows |
| to | `string` | `"2026-07-05"` | The last day the roadmap shows – up to eight weeks show single days, longer spans weeks |
| today | `string` | `"2026-06-09"` | Today – the line on the roadmap |
| onOpen | `(lane: RoadmapLane) => void` |  | Called when a lane is clicked – it also opens the lane's card |
| onAction | `(lane: RoadmapLane) => void` |  | Called by the button in a lane's card that needs you |
| loading | `boolean` |  | Gray lines in the roadmap |
| empty | `boolean` |  | Nothing planned yet |
| workspace | `string` | `"affectui"` | The workspace in the sidebar – its mark sits white on a black square |
| onNavigate | `(label: string) => void` |  | Called with the label of a sidebar item |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: To the filter, then into the roadmap's lanes
- ↑ / ↓: In the roadmap: from lane to lane
- Enter: In the roadmap: open the lane's card
- Esc: Close the lane's card

### Accessibility

- The filter lists only the states and agents that occur, each with its colour; a × on the button clears it, and when nothing matches the page says so with a way to clear
- Every lane is a button named with its health, progress, agent and target, as in Agent Roadmap
- Rings show for the keyboard only

### Motion

- Filtering narrows the lanes and they glide to their new rows
- The bars grow in and the lines to what they wait on draw in, as in Agent Roadmap; with prefers-reduced-motion nothing moves

### Responsive

- The roadmap has no card of its own – it fills the page from edge to edge and down to the bottom, scrolls inside both ways and opens on today; the months stay on top
- On phones the title and the filter stay on one line; the filter opens as a popover under its button
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell and Agent Roadmap (installed with it)

Related: agent-roadmap, agent-executions, agent-schedules, agent-step-inspector
