# Research Sidebar (Pro)

The side menu of a research app – an open notebook with its pages in a tree, recent research, and the model with its sources at the foot – that folds into a rail of icons

- Page: https://www.affectui.com/blocks/research-sidebar
- Section: Blocks · Sidebars
- Install: `npx shadcn@latest add https://www.affectui.com/r/research-sidebar.json` (needs the Pro access key)
- Import: `@/components/ui/research-sidebar`

### When to use

- The left menu of a research, notes or knowledge app: a few main places, the notebook or project that is open with its pages, and recent work
- Apps where an agent does part of the work – a new research, asking a notebook – and people should see at a glance which places an agent runs
- Apps that let people pick the model and the sources an answer may use, right where they start one

### When not to use

- A menu with many levels of nesting – the tree here is one notebook deep
- A plain settings menu with no agent or sources – a simple list of links is enough

### Usage

```tsx
import { ResearchSidebar } from "@/components/ui/research-sidebar-clean";

export function Sidebar({ notebook, recent, user }) {
  const [current, setCurrent] = useState("notes");
  const [deep, setDeep] = useState(true);
  return (
    <ResearchSidebar
      brand={{ name: "affectUI", logo: <Logo /> }}
      primary={{ label: "Start a brief", shortcut: "⌘N", onClick: startBrief }}
      onSearch={openSearch}
      nav={[
        { id: "sources", label: "Sources", icon: <BookIcon />, meta: "126" },
        { id: "projects", label: "Projects", icon: <FolderIcon />, action: { label: "New project", onClick: newProject } },
        { id: "alerts", label: "Alerts", icon: <BellIcon />, badge: "2" },
      ]}
      notebook={{
        title: notebook.name,
        items: [
          { id: "notes", label: "Interview notes", icon: <DocIcon />, meta: "12" },
          { id: "ask", label: "Ask this project", agent: true, shortcut: "⌘J" },
        ],
      }}
      // no icon: the row starts with its words
      history={{ label: "Recent", items: recent.map((r) => ({ id: r.id, label: r.title, meta: r.ago })) }}
      model={{ name: "Scout 2", logo: <Logo />, onClick: pickModel }}
      deepResearch={deep}
      onDeepResearchChange={setDeep}
      sources={{ count: 126, apps: connectedApps, onClick: openSources }}
      user={{ name: user.name, detail: user.team, avatar: user.photo }}
      current={current}
      onSelect={setCurrent}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| brand | `{ name: string; logo?: ReactNode }` |  | The app's name and its mark, on top. |
| primary | `{ label; shortcut?; busy?; onClick? }` |  | The dark button on top, drawn with the agent's pixel mark. `busy` makes the mark twinkle. |
| onSearch | `() => void` |  | Shows a search button beside the dark button. |
| nav | `ResearchSidebarItem[]` | `[]` | The main places. An item takes `icon`, and on the right `meta`, `badge`, `shortcut` or a small `action` button. |
| notebook | `{ label?; title; icon?; items; defaultOpen?; onMore? }` |  | The open notebook or project: a folder row that opens and closes its pages in a tree. With a `label`, a small heading sits above it. |
| history | `{ label?; items; onShowAll? }` |  | Recent research under its own label; `onShowAll` adds the clock button. Items without an icon start with their words. |
| model | `{ name; logo?; onClick? }` |  | The model at the foot, as a button to pick another. |
| deepResearch / onDeepResearchChange | `boolean / (on) => void` |  | The Deep research switch next to the model – shown when the handler is given. |
| sources | `{ count; apps?; onClick? }` |  | The connected sources, on top of the foot card: up to four tiles and the count. |
| user | `{ name; detail?; avatar?; onClick? }` |  | The person signed in, at the very bottom. Without a photo the first letter stands in. |
| current / onSelect | `string / (id) => void` |  | The place you're in (gray fill) and what a click picks. |
| collapsed / defaultCollapsed / onCollapsedChange | `boolean` | `false` | Folds the sidebar into a rail of icons. Leave `collapsed` out to let the panel button decide. |
| labels | `object` |  | Words for screen readers and the switch, e.g. another language. |

### Keyboard

- Tab: Moves through the buttons and rows – folded, only what you can see
- Enter / Space: Opens a place, opens or closes the notebook, flips the switch

### Accessibility

- An aside with the app's name; the open notebook and the history are labelled sections
- The place you're in carries aria-current="page"; the notebook row says whether it is expanded and which list it controls
- Folded, every icon keeps its name as a label and a tooltip; the hidden pages are inert
- Deep research is a real checkbox with role switch

### Motion

- The panel button folds the width into a 56px rail and back; the words fade, the icons stay where they are
- The notebook's pages slide open with their tree lines; the chevron turns
- The pixel mark twinkles in a diagonal wave while its agent is busy
- With reduced motion everything switches at once and nothing twinkles

### Responsive

- 272px wide by default (--ui-rsbc-w), never wider than its parent; the middle scrolls on its own while head and foot stay
- Long names end in an ellipsis; RTL mirrors the tree and the switch

### Notes for AI

- Agent places use `agent: true` – they get affectUI's pixel mark, never a sparkles icon
- Ids must be unique across nav, notebook and history; duplicates and items without an id are skipped

### Requirements

- React 19
