# Agent / Coordination (Pro)

A multi-agent kanban board with a column for every agent – tasks glide from one to the next, wait for each other, and stop where they need your OK

- Page: https://www.affectui.com/screens/agent-coordination
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/agent-coordination.json` (needs the Pro access key)
- Import: `@/components/ui/agent-coordination`

### When to use

- Several agents work towards one goal and hand tasks to each other
- Seeing at a glance who works on what, who has too much and who is free
- Showing which task holds up which, and what can start next
- Stepping in: hand a task to another agent, approve it or send it back

### When not to use

- Separate background tasks that don't depend on each other – use Agent / Inbox Board
- Planning work for people – use Kanban Board
- Following every call of a run – use Agent / Orchestration

### Usage

```tsx
import { AgentCoordinationScreen } from "@/components/ui/agent-coordination";

export default function Page() {
  const [tasks, setTasks] = useState(initialTasks);
  return (
    <AgentCoordinationScreen
      goal="Launch usage-based billing"
      tasks={tasks}                                   // the column follows the agent
      agents={[{ id: "builder", name: "Builder", color: "#0190fe" }]}
      onGoal={(goal) => api.plan(goal).then(setTasks)}
      onAssign={(task, agent) => api.assign(task.id, agent)}
      onApprove={(task) => api.approve(task.id)}
      onSendBack={(task) => api.sendBack(task.id)}
      onNavigate={(label) => router.push(routes[label])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| goal | `string` |  | What the team works towards – the title of the board |
| tasks | `{ id; title; description?; stage: "planned" \| "building" \| "review" \| "done"; agent?; by?: string[]; waitsFor?: string[]; note?; needsYou?; startedAt?; elapsed?; steps?: { label; agent?; at? }[] }[]` |  | Every task of the goal. A new agent moves the card to that column, no agent means Unassigned; a done task folds into the foot of its agent's column, so give it back to the one who made it; waitsFor holds the ids that have to be done first. Pass a stable array (state) |
| agents | `{ id; name; color? }[]` |  | The team – a column each, in this order |
| lead | `{ id; name; color? }` |  | The agent that splits the goal into tasks and hands them out |
| defaultOpen | `string \| null` | `null` | The task open on the right when the screen starts |
| onGoal | `(goal: string) => void` |  | You gave a new goal. The board shows that it is being planned until tasks changes |
| onAssign | `(task, agentId \| undefined) => void` |  | A task was dropped on another agent, or handed over on the right – undefined when it was put back to Unassigned |
| onApprove / onSendBack | `(task) => void` |  | Your answer to a task with needsYou |
| loading | `boolean` |  | Gray cards in place of the tasks, in every agent's column |
| empty | `boolean` |  | No goal yet – the field for one in the middle |
| onNavigate | `(label: string) => void` |  | Called with the label of a sidebar item |
| className | `string` |  | Extra class on the root |

### Keyboard

- J / K: From task to task, column by column
- Enter: Open the task on the right, or start the goal you typed
- Esc: Leave the field for a new goal

### Accessibility

- Each card is a button named with its title, what it does or waits for, and its agent
- Dragging has a second way: the Agent menu of an open task hands it over by keyboard
- A polite live region says how many tasks are done and how many need your OK

### Motion

- A hand-off glides the card over to the next agent's column
- A finished task shrinks into the done row at the foot of its column
- A task that waited fills up once it can go on
- A new goal deals its tasks out of the lead's mark
- With prefers-reduced-motion nothing moves – cards just change column

### Responsive

- One column per agent, at least 186px each. Where they no longer fit – a small window, an open task, a bigger team – columns fold into slim strips with the agent and its count; a click opens one, a card can be dropped on it. The board only scrolls sideways when even the strips have no room
- Up to 560px the columns stack
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell (installed with it)

Related: agent-inbox-board, agent-orchestration, kanban, delegate-board
