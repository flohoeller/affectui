# Platform Sidebar (Pro)

The flat side menu of an AI platform – the app or its assistant on top, environments as gradient squares with how their last deploy stands, and the month's GPU hours as a ring

- Page: https://www.affectui.com/blocks/platform-sidebar
- Section: Blocks · Sidebars
- Install: `npx shadcn@latest add https://www.affectui.com/r/platform-sidebar.json` (needs the Pro access key)
- Import: `@/components/ui/platform-sidebar`

### When to use

- The left menu of an AI or developer platform – models, knowledge bases, deployments – where people move between environments all day
- When each environment needs to be told apart at a glance: every one gets its own gradient square, and its last deploy shows next to it
- Apps with an assistant next to the main app: the switch on top moves between the two

### When not to use

- Pinned agents you pause and watch – use Agent Ops Sidebar
- Deep trees of pages – a sidebar with folding groups fits better

### Usage

```tsx
import { PlatformSidebar } from "@/components/ui/platform-sidebar-clean";

export function Sidebar({ envs, user }) {
  const [current, setCurrent] = useState("production");
  const [mode, setMode] = useState("home");
  return (
    <PlatformSidebar
      workspace={{ name: "Acme", logo: <Logo />, onSwitch: openWorkspaces }}
      modes={[{ id: "home", label: "Home" }, { id: "ask", label: "Ask", agent: true }]}
      mode={mode}
      onModeChange={setMode}
      onSearch={openSearch}
      notifications={{ unread: 3, onOpen: openInbox }}
      nav={[
        { id: "models", label: "Models", icon: <AiBrainIcon />, meta: "12" },
        { id: "deployments", label: "Deployments", icon: <ServerIcon />, badge: "1" },
        { id: "agents", label: "Agents", agent: true, meta: "4" },
      ]}
      spaces={{
        label: "Environments",
        items: envs.map((e) => ({ id: e.id, label: e.name, icon: <EnvIcon env={e} />, gradient: e.color, status: e.deploy, meta: e.version })),
        onAdd: newEnvironment,
      }}
      usage={{ label: "GPU hours", detail: "Dec", value: used / plan }}
      links={[{ id: "docs", label: "Documentation", icon: <FileIcon /> }]}
      user={{ name: user.name, detail: user.role, avatar: user.photo, onMenu: openAccount }}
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
| modes / mode / onModeChange | `{ id; label; agent? }[] / string / (id) => void` |  | Two views on top – the app and its assistant (`agent` draws the pixel mark); a white fill slides to the picked one. Shown only with two. |
| onSearch / notifications | `() => void / { unread?; onOpen }` |  | Search and bell buttons in the head; unread shows a red dot. |
| nav | `PlatformNavItem[]` | `[]` | The main places: `icon` or `agent` (the 3×3 grid), and `meta` (quiet number) or `badge` (dark pill). |
| spaces | `{ label?; items: PlatformSpace[]; onAdd? }` |  | Environments as gradient squares: `gradient` (iris, apricot, lagoon, ember, ocean – otherwise in turn), a white `icon` or the first letter, `status` (live, deploying, failed) and `meta` (a version or time). |
| usage | `{ label; value; detail?; onClick? }` |  | The month's compute as a ring on a white card; `value` 0–1, pink from 90%. |
| links | `{ id; label; icon?; onClick? }[]` |  | Quiet rows above the person – docs, support. |
| user | `{ name; detail?; avatar?; onMenu? }` |  | The person signed in, with a ••• button. |
| current / onSelect | `string / (id) => void` |  | The place you're in (gray fill) and what a click picks. |
| collapsed / defaultCollapsed / onCollapsedChange | `boolean` | `false` | Folds the sidebar into a rail of 32px squares. |
| labels | `object` |  | Words for buttons, the status and screen readers. |

### Keyboard

- Tab: Moves through the head buttons, the view switch, the rows and the foot – folded, only what you can see
- ← / →: With the view switch focused, move between the app and its assistant
- Enter / Space: Opens the row that has focus

### Accessibility

- An aside named after the workspace; the environments are a labelled section
- The view switch is a tablist with one tab stop; the current row has aria-current
- A deploy's state is said in words even when only a version shows; folded, every row keeps its name as a label

### Motion

- A live environment's green dot sends out a soft ring; a deploy shows a small spinner
- The white fill of the view switch slides over to the picked view; the words cross-fade in color
- The GPU ring fills to its value; the panel button folds the width into a rail, the words fade and the squares stay put
- Folded, an environment's state sits as a small dot on its square
- With reduced motion nothing pings and the spinner slows

### Responsive

- 272px wide by default (--ui-pfsb-w); the middle scrolls on its own while the GPU card and the person stay at the foot
- Long names end in an ellipsis and show in full as a tooltip; RTL mirrors the rows and the ring
- A long version or time next to an environment gives way before its name and shows in full as a tooltip; a status other than live, deploying or failed shows nothing
- When the list runs past the space, the middle fades out at the bottom

### Notes for AI

- The gradients are tones of affectUI's Iris, Apricot, Lagoon and Gradient Floor – deep enough that a white glyph stays readable; override --ui-pfsb-<name> to change one
- The assistant is drawn with the pixel mark, Agents with the 3×3 grid – never a sparkles icon
- Ids must be unique; duplicates and items without an id are skipped. A usage value that isn't a number counts as 0

### Requirements

- React 19
