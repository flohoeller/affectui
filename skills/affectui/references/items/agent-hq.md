# Agent / HQ (Pro)

Every agent you run on one live board – hover a card to trace its work across projects and outputs, open any card for its details and sign off what waits for you

- Page: https://www.affectui.com/screens/agent-hq
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/agent-hq.json` (needs the Pro access key)
- Import: `@/components/ui/agent-hq`

### When to use

- A home for the agents your team runs – Claude Code, Codex, your own bots – with what each is doing right now
- Seeing at a glance who worked where and what came out of it, and signing off what an agent waits for

### When not to use

- One run that forks into sub-agents – use Agent / Orchestration
- A list of agents to set up and edit – use Agent / Agents

### Usage

```tsx
import { AgentHqScreen } from "@/components/ui/agent-hq";

export default function Page() {
  return (
    <AgentHqScreen
      agents={agents} // [{ id, name, logo?, tone?, model?, role? }]
      projects={projects} // [{ id, name, source?, needs?, href? }]
      outputs={outputs} // [{ id, name, icon? }]
      updates={updates} // [{ id, agent, project, text, output?, ref?, at }] – oldest first
      onDecide={({ project, approved }) => signOff(project, approved)}
      onNewAgent={() => openNewAgent()}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agents | `HqAgent[]` |  | The agents on top – a maker's logo or else their pixel mark, a colour for their lines, the model and what they're for |
| projects | `HqProject[]` |  | Where they work – where it lives, what waits for you (needs) and a link to open it |
| leads | `BoardLead[]` |  | The row above the agents – who hands them work |
| destinations | `BoardDestination[]` |  | The row below the outputs – where they end up |
| outputs | `BoardOutput[]` |  | What the work turns into – pull requests, replies, tickets, docs |
| updates | `HqUpdate[]` |  | Every update today with when it landed, oldest first – the numbers and the board are drawn from them. Left out, the sample keeps arriving |
| live | `boolean` | `true` | The sample's updates keep coming; false holds the board still |
| onDecide | `({ project, agent, approved }) => void` |  | Approve or Decline on a project that waits for you |
| onNewAgent | `() => void` |  | New agent in the bar |
| loading | `boolean` |  | Gray numbers, board and updates |
| empty | `boolean` |  | No agents yet |

### Keyboard

- Tab: Through the tools, the board's agents, projects and outputs, then the updates
- Enter: Open the card or update in a window over the app
- Esc: Close the window – the focus goes back to where it was

### Accessibility

- Every card on the board is a button named with what matters – an agent's status and updates, a project's last update or what it waits for
- Each new update is announced
- Rings show for the keyboard only

### Motion

- A new update runs as a spark from the agent through its project into the output, and slides in on top of the updates
- The numbers roll up and the hour now grows in their small lines
- Hover or focus a card and its lines and the cards they join stay, the rest fades back
- All motion stops under reduced motion

### Responsive

- A card opens in a window over the whole app, the app dimmed behind it; on phones it rises as a sheet
- The four numbers sit two by two on narrower screens; below 640px the board stacks its rows
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell, Agent Board, Stat Card, Trend Chart, Dialog and Button (installed with it)

Related: agent-board, agents, agent-orchestration, agent-activity
