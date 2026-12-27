# Agent Task Log (Pro)

One board column of agent tasks, each card with the latest line of its log – fold the column and every agent's mark gathers in its head

- Page: https://www.affectui.com/components/agent-task-log
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-task-log.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-task-log-clean.json` (needs the Pro access key) – lands as `agent-task-log-clean.tsx`, import from `@/components/ui/agent-task-log-clean` – its docs: `agent-task-log-clean.md`
- Import: `@/components/ui/agent-task-log`

### When to use

- One status of a board – In Progress, In Review – where people glance at what agents are doing right now
- A side panel or dashboard corner that shows the running tasks and folds away to one line when nobody needs it
- Several of them next to each other as a small board, each column folding on its own

### When not to use

- A whole board with statuses that cards move between – use Agent Inbox Board
- The full history of one run, line by line – use Agent Activity Log; the cards here only show the latest line
- Tasks that wait for a decision – use Agent Inbox, which has Approve and Reject on the card

### Usage

```tsx
import { AgentTaskLog } from "@/components/ui/agent-task-log";

export function InProgress() {
  return (
    <AgentTaskLog
      title="In Progress"
      tasks={[
        {
          id: "checkout",
          code: "TASK-194",
          title: "Fix checkout on Safari",
          priority: "high",
          log: "Running 24 tests",
          agents: [{ id: "builder", name: "Builder" }],
          time: 252,
          unread: 2,
        },
        {
          id: "pricing",
          code: "TASK-193",
          title: "Redesign the pricing page",
          log: "Comparing with the design",
          agents: [
            { id: "reviewer", name: "Reviewer" },
            { id: "writer", name: "Writer" },
          ],
          time: 1130,
        },
      ]}
      onChat={(task) => console.log("open the chat of", task.id)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| tasks | `LogTask[]` |  | { id, title, code?, priority?, log?, agents?, time?, paused?, unread? } – log is the latest line, time the seconds worked so far, agents are { id, name, color? } |
| title | `string` | `"In Progress"` | Name of the column |
| icon | `ReactNode` |  | The mark before the title – a ring by default, blue while an agent works |
| onAdd | `(title: string) => void` |  | Called with the text of a new task. Without it there is no New Task |
| onChat | `(task: LogTask) => void` |  | Called from a card's Chat button. Without it there is no such button |
| menu | `LogMenuItem[]` |  | { id, label, icon?, onSelect? } for the ⋯ button – icon is "pause", "play", "read" or your own. Without it there is no ⋯ button |
| open | `boolean` |  | Unfolded, controlled from outside |
| defaultOpen | `boolean` | `true` | Starting state when uncontrolled |
| onOpenChange | `(open: boolean) => void` |  | Called when the head folds or unfolds the column |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Through the head, the ⋯ button, the Chat buttons and New Task
- Enter / Space: Folds or unfolds the column, opens the menu, a chat or New Task
- Enter: In the New Task field: adds the task
- ↑ / ↓ / Home / End: Move through the open menu
- Esc: Closes the menu or the New Task field and puts focus back on its button

### Accessibility

- The column is a labeled section; its head is a button with aria-expanded that also says how many tasks there are
- Folded cards are inert, so neither Tab nor a screen reader ends up in them
- Each Chat button names its task and the unread messages; a stack of marks reads out the agents' names
- Cut-off text has the full version as a tooltip

### Motion

- Folding: the cards blur out, the column closes up behind them and every agent's mark flies from its card into the head – unfolding sends each one back
- A second click in the middle of it turns the motion around from where it is
- A new line of the log comes into focus in place, and a light runs over it while the agent works; paused tasks hold still
- A new task's card opens up above New Task, and the column's height follows
- With prefers-reduced-motion everything switches without movement

### Responsive

- Fills its container up to one column's width; in narrow columns the Chat button keeps only its icon, below that the foot of a card takes two rows
- The cards scroll once they are taller than --ui-atl-max (480px), New Task stays below them
- Right-to-left works, and mixed scripts keep their own direction
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass only the latest line as log and replace it as the agent works – the column keeps no history
- time is in seconds; the card counts on by itself, so there is no need to update it every second
- Use the same agent id across tasks: an agent keeps its color and its pixel pattern, and appears only once in the head
- The column never adds or changes a task by itself – update your state in onAdd and onChat, and set unread to 0 once the chat is open

### Requirements

- React 19

Related: agent-inbox, agent-inbox-board, agent-swimlane-card, agent-activity-log
