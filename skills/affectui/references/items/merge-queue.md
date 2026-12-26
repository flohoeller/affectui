# Merge Queue (Pro)

Branches waiting to land on main, merged one after the other – a live graph of every branch with its commits, drawn back into main as it merges

- Page: https://www.affectui.com/components/merge-queue
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/merge-queue.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/merge-queue-clean.json` (needs the Pro access key) – lands as `merge-queue-clean.tsx`, import from `@/components/ui/merge-queue-clean` – its docs: `merge-queue-clean.md`
- Import: `@/components/ui/merge-queue`

### When to use

- Several branches land on main one after the other – show which one is on its way, which wait and which are in
- Coding agents that open their work as branches, merged by a bot in a fixed order
- To see at a glance which branch stopped the queue with a conflict

### When not to use

- The commits of a single branch – use Commit Trail
- What agents do step by step in a run – use Agent Activity Log
- Agents that are about to touch the same files, before anything is merged – use Conflict Radar

### Usage

```tsx
import { MergeQueue } from "@/components/ui/merge-queue";

export function Queue({ branches, resolve }) {
  return (
    <MergeQueue
      // In the order they merge
      branches={branches}
      // [{ id: "voice", name: "feat/voice-notes", commits: 4, added: 412, removed: 38, status: "merged", commit: "8c1f0b7" },
      //  { id: "session", name: "fix/session-timeout", commits: 2, status: "merging", progress: 0.5 },
      //  { id: "export", name: "feat/usage-export", commits: 3 }]
      onResolve={(branch) => resolve(branch.id)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| branches | `QueueBranch[]` |  | { id, name, commits, status?, progress?, added?, removed?, commit?, conflicts? } – in the order they merge |
| branches[].status | `"queued" \| "merging" \| "conflict" \| "merged"` |  | Where the branch stands – "queued" by default |
| branches[].progress | `number` |  | 0 to 1, how far the merge is – read while the branch is merging or in conflict |
| branches[].commits | `number` |  | How many commits it brings; the graph draws up to five of them, the row says the number |
| branches[].commit | `string` |  | The commit it became on the target, shown shortened once it is merged |
| branches[].conflicts | `number` |  | How many conflicts it ran into, shown at the top while it is in conflict |
| target | `string` |  | Where all of them go – "main" by default |
| title | `string` |  | "Merge queue" by default |
| onResolve | `(branch: QueueBranch) => void` |  | Turns the tag of a branch in conflict into a Resolve button; without it the tag says Conflict |
| className | `string` |  | An extra class on the root |

### Accessibility

- The graph is a picture of the list below it and hidden from screen readers – everything in it is there as text
- The line at the top, such as "Merging 2 of 3" or "3 conflicts", is announced when it changes
- Resolve is a real button that names its branch, with a hit area larger than it looks
- With more than eight branches the list scrolls and can be reached with Tab; ↑ and ↓ scroll it
- Every state is a word too, never only a color
- A focus ring shows only for the keyboard

### Motion

- The branch that merges is drawn piece by piece from commit to commit, with a spark at the tip and its last commit pulsing
- Once it is in, the branch turns green, and main turns green up to where the next one comes in
- In a conflict the last piece fades into red, and back once it is resolved
- What is already merged when the card appears is simply there; only what comes later is drawn
- Reduced motion shows every state at once, without any of it

### Responsive

- 420px wide, narrower in a smaller box – the graph redraws itself to fit
- Below 380px the number of commits leaves the rows, and a short lane shows fewer commits than it has
- Long names end in …; the rows and the top show them in full on hover
- The graph shows up to four branches, fewer when it gets narrow, and moves along with the one that merges
- The list has all of them; more than eight scroll in the card, the one on its way stays in sight
- Added and removed lines are written short from 10,000 on, such as 1.3M
- Mirrors in RTL – the graph keeps running from left to right
- The height stays the same from the first merge to the last, conflicts included
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Keep the order of branches as it is: the merged ones first, then the one on its way, then the ones that wait
- Only one branch at a time is merging or in conflict
- Keep each id for as long as the branch is in the list – the lines are told apart by it
- Raise progress as the merge moves on and set status to "merged" at the end; progress 1 alone doesn't close the line
- Pass commit together with the status "merged"
- Give the component a new key to start over with an empty graph

### Requirements

- React 19

Related: commit-trail, conflict-radar, agent-activity-log, agent-branches
