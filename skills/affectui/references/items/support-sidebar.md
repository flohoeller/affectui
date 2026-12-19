# Support Sidebar (Pro)

The side menu of a support inbox shared with an AI agent – queues, views that fold open as a tree, channels as brand tiles, who's online, and replies against their SLA

- Page: https://www.affectui.com/blocks/support-sidebar
- Section: Blocks · Sidebars
- Install: `npx shadcn@latest add https://www.affectui.com/r/support-sidebar.json` (needs the Pro access key)
- Import: `@/components/ui/support-sidebar`

### When to use

- The left menu of a support or success tool where people and an AI agent answer customers together
- When the team needs to see at a glance what waits: queues with counts, unread channels, who is online to take a case
- Inboxes with many views: group them, fold the groups and hang related views under one as a tree

### When not to use

- Agents you pause and watch – use Agent Ops Sidebar
- Apps with few places and no queues – a plainer sidebar is enough

### Usage

```tsx
import { SupportSidebar } from "@/components/ui/support-sidebar-clean";

export function Sidebar({ counts, team, sla, user }) {
  const [current, setCurrent] = useState("inbox");
  return (
    <SupportSidebar
      workspace={{ name: "Acme", logo: <Logo /> }}
      onSearch={openSearch}
      nav={[
        { id: "inbox", label: "Inbox", icon: <InboxIcon />, badge: counts.inbox },
        { id: "mentions", label: "Mentions", icon: <AtIcon />, dot: counts.mentions > 0 },
        { id: "drafts", label: "Agent drafts", agent: { id: agent.id, busy: agent.writing }, meta: counts.drafts },
      ]}
      groups={[
        { id: "views", label: "Views", items: [{ id: "all", label: "All conversations", icon: <ChatIcon />, children: [
          { id: "open", label: "Open", icon: <TagIcon />, meta: counts.open },
          { id: "snoozed", label: "Snoozed", icon: <ClockIcon />, meta: counts.snoozed },
        ] }] },
        { id: "channels", label: "Channels", items: [
          { id: "email", label: "Email", tile: { icon: <GmailLogo /> }, dot: true },
          { id: "hubspot", label: "HubSpot tickets", tile: { icon: <HubSpotLogo /> } },
        ] },
        { id: "team", label: "Team", items: team.map((p) => ({ id: p.id, label: p.name, person: { avatar: p.photo, presence: p.status } })) },
      ]}
      sla={{ label: "First reply", value: sla.median, onTime: sla.onTime, atRisk: sla.atRisk, breached: sla.breached }}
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
| workspace | `{ name; logo? }` |  | The workspace on top. |
| onSearch | `() => void` |  | Shows a search button in the head. |
| nav | `SupportItem[]` | `[]` | The queues on top. Each item has a gray `icon`, a `tile` (brand logo on white, or `color` for a solid tile), a `person` (photo and presence) or `agent` (pixel mark, `busy` twinkles); on the right `badge` (blue round count), `meta` (quiet number) or `dot` (unread). |
| groups | `{ id; label; items; defaultOpen? }[]` | `[]` | Folding groups below; an item's `children` hang under it as a tree (one level) that folds on its own small button (`defaultOpen`). |
| sla | `{ label; value?; onTime; atRisk?; breached?; onClick? }` |  | How replies keep to their SLA – a bar of on time (blue), at risk (light pink) and breached (pink), with the counts below. |
| user | `{ name; detail?; avatar?; onSettings? }` |  | The person signed in, on a small card with a settings button. |
| current / onSelect | `string / (id) => void` |  | The place you're in (gray fill) and what a click picks. |
| collapsed / defaultCollapsed / onCollapsedChange | `boolean` | `false` | Folds the sidebar into a rail of 32px squares. |
| labels | `object` |  | Words for buttons, presence, the SLA and screen readers. |

### Keyboard

- Tab: Moves through the head, the rows, the group headings and the foot – a shut group and, folded, everything hidden is skipped
- Enter / Space: Opens a row, or folds a group open or shut

### Accessibility

- An aside named after the workspace; each group is a labelled section, its heading a button with aria-expanded
- A shut group is inert, so nothing inside it can be reached; the current row has aria-current
- Presence and unread dots are said in words; the SLA bar is read out as its counts

### Motion

- A group, and a tree under a row, slides open and shut and its chevron turns
- The agent's pixel mark twinkles in a diagonal wave while it writes drafts
- The SLA bar grows to its shares; the fold key turns its arrows and the width folds into a rail
- With reduced motion nothing slides or twinkles

### Responsive

- 272px wide by default (--ui-spsb-w); the middle scrolls on its own while the SLA and the person stay at the foot
- Long names end in an ellipsis and show in full as a tooltip; RTL mirrors the rows, the tree and the fold key
- When the groups run past the space, the middle fades out at the bottom

### Notes for AI

- The agent is always drawn with the pixel mark – never a sparkles icon
- Ids must be unique across the whole menu; duplicates and items without an id are skipped, and so are groups with a repeated id. SLA counts that aren't positive numbers count as 0 and are shown in the reader's number format
- Presence other than online, away or offline shows no dot
- The sidebar is a white card with its own corners and shadow – put it on a gray page, with a little space around it

### Requirements

- React 19
