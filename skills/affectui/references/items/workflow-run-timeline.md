# Workflow Run Timeline (Pro)

The runs of an automation on a time axis – each run a track with its phases as colored segments, a now line, and the approvals still waiting on a person

- Page: https://www.affectui.com/components/workflow-run-timeline
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/workflow-run-timeline.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/workflow-run-timeline-clean.json` (needs the Pro access key) – lands as `workflow-run-timeline-clean.tsx`, import from `@/components/ui/workflow-run-timeline-clean` – its docs: `workflow-run-timeline-clean.md`
- Import: `@/components/ui/workflow-run-timeline`

### When to use

- People need to see the runs of an automation over hours or days – where each one is, what it waits on, which ones broke
- Outreach sequences, lead routing, onboarding flows, approvals and other workflows that mix integrations, AI agents and people

### When not to use

- When people build or edit the workflow itself – use Flow Builder
- When one run takes seconds and the spans inside it matter – use Trace Waterfall
- When agent tasks are planned into fixed sessions – use Scheduled Runs

### Usage

```tsx
import { WorkflowRunTimeline, type WorkflowRun } from "@/components/ui/workflow-run-timeline";

export function Runs({ runs }: { runs: WorkflowRun[] }) {
  return (
    <WorkflowRunTimeline
      title="New demo request → intro email"
      runs={runs} // { id, label, subject?, scheduled?, until?, phases: { id, kind, title, start, end?, status?, note? }[] }
      from={weekStart}
      to={weekEnd}
      labels={{ wait: "Waiting for reply" }}
      onShift={(dir) => moveRange(dir)}
      onOpen={(id) => openRun(id)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| runs | `WorkflowRun[]` |  | The runs, one per row – each with a label, an optional subject and its phases; scheduled runs are drawn faded at their planned time. until is when a run is planned to be finished, e.g. its follow-up date: its track runs on to it past now |
| title | `string` | `"Runs"` | On the tray above the timeline, next to a short summary – how many runs, how many need you or failed, what's coming |
| from | `number \| Date` |  | Where the axis starts – runs wholly before or after the range are left out |
| to | `number \| Date` |  | Where the axis ends – ticks are spaced to fit the width, from 1 to 24 hours; a range under a day is a live view in seconds or minutes, with no day row and a dashed line at every time |
| now | `number` |  | A clock you control – without it the now line follows real time |
| labels | `Partial<Record<PhaseKind, string>>` |  | Your own names for the kinds in the legend: trigger, lookup, agent, approval, action, wait, record |
| onShift | `(dir: -1 \| 1) => void` |  | Shows buttons beside the range to move it earlier or later |
| onOpen | `(id: string) => void` |  | Called when a run's track is clicked or picked with Enter |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves from run to run – a focused run shades its span on the axis and opens its card
- Enter / Space: Opens the run (onOpen)

### Accessibility

- Runs are a list of buttons; each one reads its label, subject, status and times, e.g. “Run #1283, Vela Freight – Needs you, 05:30 to now”
- The card of the focused run is a tooltip tied to it (aria-describedby), with every phase and how long it took
- Status is written out (“Needs you”, “Failed”), not only drawn as a color
- The pulsing heads and the twinkling agent mark stop with reduced motion

### Motion

- Running phases grow with the now line in pink, with a ring head and a soft halo that pings; the hatched fill in the track grows with them and a sheen runs across it
- A phase that waits for a person is dashed and pings faster until someone acts
- Pointing at a run fades the others and shades its span from start to end across the chart

### Responsive

- The chart keeps at least 620px and scrolls sideways inside its card on narrow screens; the legend and range wrap below
- Phase names only show under lines wide enough for them – the card always has them all
- Many runs scroll inside the chart under an axis that stays on top, with a fade where more is below – set --ui-wrt-max-height (default 560px) to change the height
- Long run names, subjects, phase names and notes are cut with an ellipsis, the full text is in the track's tooltip and the card; right-to-left pages keep time running left to right
- Dark mode built in; colors are CSS variables on .ui-wrt

### Requirements

- React 19

Related: scheduled-runs, trace-waterfall, flow-builder, approval-card
