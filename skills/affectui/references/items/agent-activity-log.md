# Agent Activity Log (Pro)

Everything an agent did on a run as a log you read like a story – sub-agents branch off on their own lanes and merge back in, questions wait right in the log

- Page: https://www.affectui.com/components/agent-activity-log
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-activity-log.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-activity-log-clean.json` (needs the Pro access key) – lands as `agent-activity-log-clean.tsx`, import from `@/components/ui/agent-activity-log-clean` – its docs: `agent-activity-log-clean.md`
- Import: `@/components/ui/agent-activity-log`

### When to use

- Showing everything an agent did on a run in plain sentences – what it read, edited, called and ran, with the files and tools as chips
- Runs where the agent hands work to sub-agents: each gets a lane of its own beside the main run and joins back in where its work is merged
- Keeping people in the loop: messages arrive as quotes and questions wait with Approve and Not now, right in the log

### When not to use

- Rewinding a run to an earlier point and trying again – use Agent Checkpoints
- Who started whom inside one run, as a tree – use Agent Tree
- How long each step took, on a time axis – use Trace Waterfall

### Usage

```tsx
import { AgentActivityLog, type ActivityEntry } from "@/components/ui/agent-activity-log";

const agents = [
  { id: "builder", name: "Builder" },
  { id: "checkout", name: "Checkout agent", color: "#8b5cf6" },
];

const entries: ActivityEntry[] = [
  { id: "1", group: "Plan", kind: "read", agent: "builder", action: "read the brief in", chip: { label: "#pricing-launch" }, at: Date.now() - 600_000 },
  { id: "2", group: "Plan", kind: "tool", agent: "builder", action: "handed checkout to a sub-agent", at: Date.now() - 540_000 },
  // A thread forks off the main entry right before its first entry
  { id: "3", group: "Build", thread: "checkout", kind: "edit", agent: "checkout", action: "added Stripe checkout to", chip: { label: "checkout.ts" }, after: "+62 −8" },
  { id: "4", group: "Build", kind: "edit", agent: "builder", action: "created", chip: { label: "PricingTable.tsx" }, status: "running" },
  // …and joins back in where a main entry merges it
  { id: "5", group: "Build", kind: "tool", agent: "builder", action: "merged it into", chip: { label: "PR #482", href: "https://github.com/acme/web/pull/482" }, merges: ["checkout"] },
];

export function Run() {
  return <AgentActivityLog entries={entries} agents={agents} task="Ship the pricing page" onAnswer={(e, answer) => agent.reply(e.id, answer)} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| entries | `ActivityEntry[]` |  | { id, kind, agent?, action, chip?, after?, quote?, badge?, status?, answer?, at?, group?, thread?, merges? } in the order they happened – pass them again whenever one is added or changes |
| kind | `"read" \| "edit" \| "tool" \| "message" \| "test" \| "ask" \| "done" \| "error"` |  | Per entry – read out to screen readers; ask gets Approve and Not now, error a red dot |
| chip | `{ label, icon?, href? }` |  | Per entry – the file, tool, thread or PR as a small chip; with href it opens in a new tab |
| thread | `string` |  | Per entry – the sub-agent's thread it belongs to; leave out for the main run. A thread forks off the main entry right before its first entry |
| merges | `string[]` |  | Per main entry – the threads it merges; their lanes join back in here. A thread nobody merges stays in its lane |
| status | `"running" \| "done" \| "failed"` | `"done"` | Per entry – running gets the dark blue, pulsing dot and a shimmer over its row; failed a red dot and a red badge |
| agents | `ActivityAgent[]` |  | { id, name, color?, person? } – the mark and name before each entry; one agent alone is blue, a person is the full mark in ink |
| onAnswer | `(entry, answer: "approved" \| "denied") => void` |  | Approve or Not now was pressed on a question – set the entry's answer. Without it, questions show no buttons |
| task | `string` |  | What the run is for, next to the title |
| formatTime | `(at: Date) => string` | `9:12 AM` | Formats at |
| title | `string` | `"Activity"` | Shown on top |
| empty | `string` | `"Nothing happened yet"` | Shown without entries |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves to the log, then through its links and the Approve and Not now buttons
- ↑ / ↓: Scrolls the log once it has focus
- Enter / Space: Opens a chip's link or answers a question

### Accessibility

- The log is a labelled region that can be focused and scrolled from the keyboard; the card shows the focus ring
- Every entry starts with what kind of thing happened for screen readers – "Edit:", "Question:" – then reads as one sentence
- Times are <time> elements with a machine-readable date
- The count on top – or "Working" while the agent works – is announced politely when it changes
- The rail is decoration and hidden from screen readers; status is never color alone – failures have a badge, answers are written out

### Motion

- A new entry blurs in; the line draws itself out from the dot before it to the new one, with a short spark running at its tip that fades from full at the front to nothing behind, and the new dot lands as the line reaches it
- Lines already there stay still – only the new piece draws
- A sub-agent's lane bends out of the main line under a short straight stem and bends back into the entry that merges it
- The entry the agent works on: a soft pulse around its dark blue dot, one light sweep over its whole row, and its mark twinkles
- With prefers-reduced-motion everything simply appears

### Responsive

- Entries wrap; the dots are measured, so the rail follows quotes and long lines
- Past its max height the log scrolls inside the card, fades out at its edges and follows new entries – unless you scrolled up to read
- Narrow, the task steps back and the time moves under the sentence
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Append entries in the order they happened – never reorder; forks and merges come from thread and merges alone
- Put a sub-agent's entries on a thread and mark the main entry that merges them with merges – without it the lane stays open
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon
- The rail's blue is --ui-aal-link (#83c7fe), the current dot --ui-aal-head; the scroll height is --ui-aal-max

### Requirements

- React 19

Related: agent-checkpoints, agent-tree, trace-waterfall, agent-inbox
