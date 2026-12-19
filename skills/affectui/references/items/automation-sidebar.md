# Automation Sidebar (Pro)

The side menu of a workflow automation app – each workflow with the apps it connects and a strip of its last runs, what runs right now, and the task runs left

- Page: https://www.affectui.com/blocks/automation-sidebar
- Section: Blocks · Sidebars
- Install: `npx shadcn@latest add https://www.affectui.com/r/automation-sidebar.json` (needs the Pro access key)
- Import: `@/components/ui/automation-sidebar`

### When to use

- The left menu of a workflow or automation tool – Zapier-, n8n- or Make-like apps, internal ops tooling
- When people need to see at a glance which workflows run fine and which failed lately, without opening each one

### When not to use

- Agents you pause and watch one by one – use Agent Ops Sidebar
- A support inbox – use Support Sidebar

### Usage

```tsx
import { AutomationSidebar } from "@/components/ui/automation-sidebar-clean";

export function Sidebar({ workflows, usage, user }) {
  const [current, setCurrent] = useState("home");
  return (
    <AutomationSidebar
      workspace={{ name: "Acme", logo: <Logo />, plan: "Pro", onSwitch: openSwitcher }}
      create={{ label: "New workflow", onClick: createWorkflow }}
      onSearch={openSearch}
      nav={[
        { id: "home", label: "Home", icon: <HomeIcon /> },
        { id: "runs", label: "Runs", icon: <PlayIcon />, live: runningNow > 0, badge: failedToday || undefined },
      ]}
      flows={{
        label: "Pinned",
        onAdd: pinWorkflow,
        items: workflows.map((w) => ({
          id: w.id,
          label: w.name,
          apps: w.apps.map((a) => <AppLogo key={a} app={a} />),
          agent: w.usesAgent ? { id: w.agentId, busy: w.running } : undefined,
          runs: w.lastRuns.map((r) => r.status), // "ok" | "failed" | "skipped" | "running"
          paused: w.paused,
        })),
      }}
      usage={{ label: "Task runs", used: usage.used, limit: usage.limit, detail: "Resets Jan 1", action: { label: "Upgrade", onClick: upgrade } }}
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
| workspace | `{ name; logo?; plan?; onSwitch? }` |  | The workspace on top with its plan; with onSwitch it opens a switcher. |
| create | `{ label; onClick }` |  | The main button – the one dark thing in the menu. |
| onSearch | `() => void` |  | Shows a search button next to it. |
| nav | `AutomationNavItem[]` | `[]` | The places: `icon`, `meta` (quiet text), `badge` (blue round count), `live` (a pulsing blue dot – something runs now). |
| flows | `{ label?; items; onAdd? }` |  | Workflows, each with `apps` (brand logos, trigger first – two are shown), or `agent` for one an AI agent runs (pixel mark), `runs` (the last ones, oldest first, up to 8) and `paused`. |
| usage | `{ label; used; limit; detail?; action? }` |  | Task runs this month as a bar – pink from 90%. |
| user | `{ name; detail?; avatar?; onSettings? }` |  | The person signed in. |
| current / onSelect | `string / (id) => void` |  | The place you're in and what a click picks. |
| collapsed / defaultCollapsed / onCollapsedChange | `boolean` | `false` | Folds the sidebar into a rail of 32px squares. |
| labels | `object` |  | Words for buttons, run states and screen readers. |

### Keyboard

- Tab: Moves through the workspace, the fold key, the main button, the rows and the foot – folded, everything hidden is skipped
- Enter / Space: Opens a row or presses a button

### Accessibility

- An aside named after the workspace; the current row has aria-current
- Each workflow row says its last runs in words ("Last runs: 7 succeeded, 1 running") – the strip itself is hidden from screen readers
- The live dot is said as "running now"; folded, every row keeps its name

### Motion

- A dot pings softly where something runs now; a running run breathes in the strip
- The pixel mark twinkles while an agent works
- Folding narrows the sidebar into a rail; words fade, the second app logo slips behind the first
- With reduced motion nothing pings, breathes or slides

### Responsive

- 272px wide by default (--ui-amsb-w); the middle scrolls on its own and fades out at the bottom while there is more
- Long names end in an ellipsis and show in full as a tooltip; RTL mirrors the rows and the fold key
- A long plan name gives way before the workspace name; task runs from 100,000 shorten (12.5M) with the full figure in the tooltip

### Notes for AI

- The sidebar sits flush on the app's gray page (--aui-subtle); put the main area beside it as its own white panel with 8px around it. In dark mode the logo tiles turn dark too
- Runs other than ok, failed, skipped or running are left out; ids must be unique – duplicates and items without an id are skipped
- An agent is always drawn with the pixel mark – never a sparkles icon

### Requirements

- React 19
