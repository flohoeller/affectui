# Agent Incident Card (Pro)

An agent that started failing as a two-line card whose small error line grows into a chart – with what changed right before, the failed runs and a button to roll it back

- Page: https://www.affectui.com/components/agent-incident-card
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-incident-card.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-incident-card-clean.json` (needs the Pro access key) – lands as `agent-incident-card-clean.tsx`, import from `@/components/ui/agent-incident-card-clean` – its docs: `agent-incident-card-clean.md`
- Import: `@/components/ui/agent-incident-card`

### When to use

- One agent that suddenly fails more often – say what is wrong, since when and what changed right before
- When there is one clear way back: an earlier prompt, model or tool version
- In a list of incidents, a chat or a dashboard, folded to two lines until someone opens it

### When not to use

- Several agents side by side – use Agent Fleet or Agent Monitor
- Finding the cause among many – use Root Cause Tree
- One failed tool call in detail – use Tool Call Lens

### Usage

```tsx
import { AgentIncidentCard } from "@/components/ui/agent-incident-card";

export function RefundIncident({ incident }) {
  return (
    <AgentIncidentCard
      title="Refunds are failing"
      agent={{ id: "refunds", name: "Support agent" }}
      status={incident.status}
      points={incident.errorRate} // [{ time: 1766570400000, value: 0.02 }, …]
      usual={0.02}
      startedAt={incident.startedAt}
      endedAt={incident.endedAt}
      changes={[{ id: "v14", time: incident.changedAt, label: "Prompt v14" }]}
      cause={{ title: "Prompt v14 went live", detail: "2 minutes before the first error" }}
      affected={41}
      runs={[{ id: "4821", label: "Refund order 4821", error: "Amount is missing", icon: <StripeLogo /> }]}
      action={{ label: "Roll back to v13", busy: "Rolling back", done: "Rolled back" }}
      onAction={() => api.rollBack("v13")}
      onViewRuns={() => router.push("/runs?failed")}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | What is wrong, in a few words |
| agent | `{ id, name, color? }` |  | Whose incident it is – its pixel mark comes from the id |
| status | `"ongoing" \| "recovering" \| "resolved"` |  | Shown in the tag – "ongoing" by default |
| points | `{ time, value }[]` |  | The line; time in ms since 1970. New points at the end run in smoothly |
| usual | `number` |  | What is normal, as a dashed line with its value below the chart |
| format | `(value: number) => string` |  | How a value reads – percent of 0–1 by default |
| startedAt / endedAt | `number` |  | When it went wrong and when it was over, in ms – the time in between shows next to the clock |
| changes | `IncidentChange[]` |  | { id, time, label, kind? } – marks in the chart; kind is "change" (default) or "fix" |
| cause | `{ title, detail?, icon? }` |  | The likely cause in a box below the chart – with a pencil unless you pass an icon |
| affected | `number` |  | How many runs failed in all – the number of runs you pass by default |
| runs | `IncidentRun[]` |  | { id, label, error, icon? } – the first three are shown |
| action | `{ label, busy?, done? }` |  | The main button's texts – "Roll back", "Rolling back" and "Rolled back" by default |
| onAction | `() => void \| Promise<unknown>` |  | The main button was pressed; it stays busy until your promise is done and offers "Try again" if it fails. Without it there is no such button |
| onViewRuns | `() => void` |  | "View runs" was pressed – without it there is no such button |
| open / defaultOpen | `boolean` |  | Controlled, or open at the start |
| onOpenChange | `(open: boolean) => void` |  | The card was opened or folded |
| className | `string` |  | An extra class on the root |

### Accessibility

- The two lines at the top are one button that says whether the card is open; Enter or Space opens and folds it
- Folded, the chart, the runs and the buttons are out of reach for the keyboard and screen readers
- The chart reads as one sentence – the value now, what is usual and each change with its time
- The main button says what it is doing ("Rolling back", "Rolled back") and can't be pressed twice
- "Recovering" and "resolved" are announced once; new points are not
- The status is always a word too, never only a color
- A focus ring shows only for the keyboard

### Motion

- Opening, the small line glides down and grows into the chart, out of focus while it is fast and sharp when it lands; the rest comes into focus just after it
- Folding runs the same way back, a little faster; a click half-way turns it around from where it is
- New points run in smoothly and the dot at the end pulses until it is resolved
- The main button blurs from one text to the next without changing its width
- Reduced motion switches at once, without any of it

### Responsive

- 360px wide, narrower in a smaller box; below 310px the small line gets shorter and the clock icon goes
- Long titles, names, runs and errors end in …; titles, names and the cause show in full on hover
- The marks' labels stay inside the chart and move aside for each other; when it gets too tight the newest ones stay and only the older lines remain
- Pointing at the chart shows the value and its time; after a touch it stays a moment longer
- On touch screens the buttons are 40px high
- Over more than a day the chart shows dates; long histories are thinned out without losing a spike
- Off screen nothing is drawn until the card comes back into view
- Mirrors in RTL – the chart keeps running from left to right
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Say what is wrong in the title, not the agent's name – "Refunds are failing"
- Start points well before startedAt, so the calm stretch shows next to the spike
- changes and cause belong together: put the likely cause in both
- Return a promise from onAction, so the button stays busy until the roll back is done
- Set status and endedAt from your data – the card does not decide on its own that it is over
- Pass times in ms, not seconds

### Requirements

- React 19

Related: agent-swimlane-card, root-cause-tree, agent-monitor, tool-call-lens
