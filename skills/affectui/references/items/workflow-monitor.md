# Workflow Monitor (Pro)

An agent at work in its browser with a live log below – every page it visits gets a row, every click and entry a dot, and Take over hands you the screen

- Page: https://www.affectui.com/blocks/workflow-monitor
- Section: Blocks · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/workflow-monitor.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/workflow-monitor-clean.json` (needs the Pro access key) – lands as `workflow-monitor-clean.tsx`, import from `@/components/ui/workflow-monitor-clean` – its docs: `workflow-monitor-clean.md`
- Import: `@/components/ui/workflow-monitor`

### When to use

- An agent that does its work in a browser – a setup, a CRM, a portal or a tool without an API – and people want to watch it live and see afterwards what it did, page by page
- Ops and support tools where a person can step in: take over the screen, fix something, hand it back

### When not to use

- Runs of an automation over days, no live agent – use Workflow Run Timeline on its own
- Only the agent in its browser – use Computer Use on its own
- One run in depth, step by step with its calls – use Run Inspector

### Usage

```tsx
import { WorkflowMonitor } from "@/components/ui/workflow-monitor";

export function Monitor({ runs, session }) {
  return (
    <WorkflowMonitor
      title="New signup → workspace setup"
      agent={{
        agent: { id: "setup", name: "Setup agent" },
        model: { name: "Opus 5.5" },
        url: session.url,
        steps: session.steps,
        current: session.current,
        cursor: session.cursor,
        control: session.control,
        onTakeOver: session.takeOver,
        onHandBack: session.handBack,
        children: <img src={session.screenshot} alt="" />,
      }}
      // the agent's log: a run per page it visits, a phase per click (start = end) or entry, and one for who has the
      // screen – "running" while the agent works, "needs-you" while you have it
      runs={session.pages}
      from={session.startedAt}
      to={session.startedAt + 60_000}
      labels={{ trigger: "Open", action: "Click", record: "Type", approval: "You" }}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` | `"Workflow"` | The workflow's name – the label of the block's region for screen readers |
| agent | `ComputerUseProps` |  | Everything Computer Use takes – the agent, model, url, steps, current step, cursor, control, Take over / Hand back and the page as children |
| runs | `WorkflowRun[]` |  | The log below – a run per page the agent visits, its clicks and entries as phases on it; a phase with start = end is a dot |
| from / to | `number \| Date` |  | The range of the time axis – under a day it runs in seconds or minutes, with no day row |
| now | `number` |  | A clock you control – without it the now line follows real time |
| labels | `Partial<Record<PhaseKind, string>>` |  | Your own names for the phase kinds in the legend |
| onShift | `(dir: -1 \| 1) => void` |  | Shows buttons beside the range to move it |
| onOpen | `(id: string) => void` |  | Called when a run on the timeline is clicked |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves through Take over / Hand back and the runs – a focused run opens its card
- Enter / Space: Opens the run, takes over or hands back

### Accessibility

- The block is a labelled region named after the workflow; the agent's steps stay in a list for screen readers
- Computer Use lists every step for screen readers and announces its state; each run on the timeline is a button with its status and times
- The cursor, the shimmer and the growing lines stop with reduced motion

### Motion

- The agent's cursor glides through the page and presses in on every click
- Below, the page it's on grows a pink line with the now line, a dot lands for every click and a short line for every entry; a new page starts a new row, and the line turns orange the moment you take over

### Responsive

- One card at every width: the agent's browser with Take over on the page's corner, the log on a light tray below, the legend under it; the browser is 2:1, 16:10 in narrow cards
- The log is three rows tall – more pages scroll inside the tray and fade out at its bottom; on phones it keeps 620px and scrolls sideways
- Dark mode built in, following the two components

### Requirements

- React 19
- Computer Use and Workflow Run Timeline – they install with it

Related: computer-use, workflow-run-timeline, run-inspector, mission-timeline
