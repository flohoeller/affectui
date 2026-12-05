# Agent / Workload (Pro)

How busy every agent is, hour by hour – an activity map of each one's run limit with the hour now filling live, the busiest hour, the longest wait and every agent's load right now

- Page: https://www.affectui.com/screens/agent-workload
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/agent-workload.json` (needs the Pro access key)
- Import: `@/components/ui/agent-workload`

### When to use

- Seeing at a glance when each agent is busy, when it is quiet and when it runs into its limit of runs at once
- Finding the hours where runs had to wait, and moving batch work or raising a limit before the next busy stretch

### When not to use

- Every single run on a timeline – use Agent / Executions
- What the agents cost – use Agent / Usage

### Usage

```tsx
import { AgentWorkloadScreen } from "@/components/ui/agent-workload";

export default function Page() {
  return (
    <AgentWorkloadScreen
      agents={agents} // [{ id, name, color?, limit, load: [0–1 per hour up to now], forecast?, runs?: [per hour], waits?: [seconds per hour] }]
      runsYesterday={stats.runsYesterday}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` | `"Workload"` | The page's title in the bar |
| agents | `AwlAgent[]` |  | Every agent – id, name, the color of its mark, its limit of runs at once, today's load per hour from 00:00 up to the hour running now (0–1 of the limit), what to expect for the hours ahead, the runs and the longest wait in each hour. Left out, a sample that follows the clock |
| runsYesterday | `number` |  | Runs yesterday up to the same time – the change under Runs today |
| now | `number` |  | Where now stands, epoch ms – defaults to the clock |
| loading | `boolean` |  | Gray map, numbers and agents |
| empty | `boolean` |  | No agent ran today |

### Keyboard

- ← / → / ↑ / ↓: From square to square – the map is one stop in the tab order, the tip follows
- Home / End: To the first or last half hour of the row
- Esc: Hide the tip
- ↑ / ↓: From agent to agent in Agents – the list is one stop in the tab order
- Enter: Open the agent on the right – again on the open agent folds it away

### Accessibility

- The map is named as a whole; each square picked from the keyboard is announced with its agent, half hour and load
- Each agent row is a button that reads its load now, its hours at the limit, its peak and its runs, and says whether it is open
- The load is told by the shade and in numbers, never by color alone; rings show for the keyboard only

### Motion

- The squares come in as a diagonal wave on first load
- The half hour running now fills as the minutes pass and breathes softly; now's pill moves along the axis
- All motion stops under reduced motion

### Responsive

- Narrower screens put the numbers two by two and drop the runs column
- On phones the map shows one square an hour, the three numbers sit tight side by side and the meters give way to the percent
- An agent opens in the App Shell's work area – resizable, and it folds away: its numbers today, its day hour by hour and the stretches at its limit
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell (installed with it)

Related: agent-executions, agent-usage, agent-activity, agent-schedules
