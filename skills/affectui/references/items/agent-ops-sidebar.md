# Agent Ops Sidebar (Pro)

The side menu of an app that runs AI agents – pinned agents as cards with the apps they use and a switch to pause them, and a bar per hour for the last 24 hours

- Page: https://www.affectui.com/blocks/agent-ops-sidebar
- Section: Blocks · Sidebars
- Install: `npx shadcn@latest add https://www.affectui.com/r/agent-ops-sidebar.json` (needs the Pro access key)
- Import: `@/components/ui/agent-ops-sidebar`

### When to use

- The left menu of an app where AI agents run in the background – automations, support, sales ops – and people need to see which agents are on and pause one fast
- When it matters how each agent works: the tools it goes through, in order, show at a glance what it touches
- Ops views where a quick health check belongs on every page: runs per hour and the hours with retries

### When not to use

- One agent in depth, run by run – use Agent Run or Run Inspector in the main area
- Many agents to manage at once – a table or Agent Fleet does that better; pin only the few that matter

### Usage

```tsx
import { AgentOpsSidebar } from "@/components/ui/agent-ops-sidebar-clean";

export function Sidebar({ agents, hours, user }) {
  const [current, setCurrent] = useState("agents");
  return (
    <AgentOpsSidebar
      workspace={{ name: "Acme", logo: <Logo />, onSwitch: openWorkspaces }}
      search={{ label: "Find an agent", shortcut: "/", onOpen: openSearch }}
      nav={[
        { id: "agents", label: "Agents", agent: true, meta: "8" },
        { id: "runs", label: "Runs", icon: <PlayListIcon /> },
        { id: "approvals", label: "Approvals", icon: <CheckIcon />, badge: "2" },
      ]}
      agents={agents.map((a) => ({
        id: a.id,
        name: a.name,
        on: a.enabled,
        busy: a.running,
        runs: a.runsToday,
        tools: a.tools.map((t) => ({ id: t.id, name: t.name, icon: <AppLogo app={t.app} /> })),
      }))}
      onToggleAgent={(id, on) => setEnabled(id, on)}
      activity={{ hours, retries: hoursWithRetries, status: { label: "Healthy", tone: "ok" } }}
      user={{ name: user.name, detail: user.role, avatar: user.photo, onSettings: openSettings }}
      current={current}
      onSelect={setCurrent}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| workspace | `{ name; logo?; onSwitch? }` |  | The workspace on top; with `onSwitch` it is a button with the up-down chevron. |
| search | `{ label?; shortcut?; onOpen }` |  | A search row at the top of the list, with its key on the right. |
| nav | `AgentOpsNavItem[]` | `[]` | The main places: `icon` or `agent` (pixel mark), and `meta` (quiet number) or `badge` (dark pill). |
| agents | `AgentOpsAgent[]` | `[]` | Pinned agents as cards: `on`, `busy` (the mark twinkles), `color`, `runs` and up to four `tools` – their logos on white tiles that overlap a little (`color` fills a tile instead). |
| onToggleAgent | `(id, on) => void` |  | Shows the switch on every card – pause or run an agent. |
| onSelectAgent / onFilterAgents | `(id) => void / () => void` |  | Open an agent; the filter button next to the label. |
| activity | `{ hours: number[]; retries?: number[]; status? }` |  | Runs per hour (up to 24, the last is the current hour), the indexes of hours with retries (pink) and a status. |
| user | `{ name; detail?; avatar?; onSettings? }` |  | The person signed in, with a settings button. |
| current / onSelect | `string / (id) => void` |  | The place or agent you're in (gray fill) and what a click picks. |
| collapsed / defaultCollapsed / onCollapsedChange | `boolean` | `false` | Folds the sidebar into a rail of 32px squares. |
| labels | `object` |  | Words for headings, counts and screen readers. |

### Keyboard

- Tab: Moves through the rows, agents and switches – folded, only what you can see
- Space: Pauses or runs the agent whose switch has focus
- ← / → / Home / End: With the chart focused, move through the hours – each shows its card
- Esc: Hides the hour's card

### Accessibility

- An aside named after the workspace; the pinned agents and the last 24 hours are labelled sections
- Every switch is a checkbox with role switch, named after its agent
- The whole card is one button named after its agent; the tools say in words what the agent works through; the chart is one image with the total and the hours with retries

### Motion

- The mark of an agent at work twinkles in a diagonal wave
- The bar of the current hour grows as runs come in and pulses softly while the hour is still open
- Cards lift a little on hover; a paused agent's tools turn gray; the panel button folds the width into a rail
- Hovering a bar dims the others and lifts a small card in over it with the hour, its runs and whether it had retries
- Folded, each agent is its mark on a light square of its own color
- With reduced motion nothing twinkles or pulses

### Responsive

- 272px wide by default (--ui-aosb-w); the middle scrolls on its own while the chart and the person stay at the foot
- Long names end in an ellipsis and show in full as a tooltip; RTL mirrors the switches and the chart
- When the pinned agents run past the space, the list fades out at the bottom; more than four tools show as three logos and +N

### Notes for AI

- Agents always use the pixel mark, in their own color – never a sparkles icon
- Ids must be unique; duplicates and items without an id are skipped. Runs and hours that aren't numbers count as 0

### Requirements

- React 19
