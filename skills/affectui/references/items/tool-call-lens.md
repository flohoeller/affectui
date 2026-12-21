# Tool Call Lens (Pro)

Every tool call an agent made as a bar over time and latency – mark a window to see its p95, results and calls, and the agent explains what happened

- Page: https://www.affectui.com/components/tool-call-lens
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/tool-call-lens.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/tool-call-lens-clean.json` (needs the Pro access key) – lands as `tool-call-lens-clean.tsx`, import from `@/components/ui/tool-call-lens-clean` – its docs: `tool-call-lens-clean.md`
- Import: `@/components/ui/tool-call-lens`

### When to use

- An agent that calls tools, and you want to see at a glance when its calls got slow or failed
- Finding a bad stretch: mark it, read its p95 against the usual one, and let the agent say what happened
- An incident review – the burst stands out in the chart, the note next to it explains it

### When not to use

- A single tool call with its arguments and result – use Tool Call Card
- The steps of one run over time – use Trace Waterfall
- How fast an agent answers, hour by hour, against a target – use Latency Range
- Which agent did what when in a multi-agent run – use Agent Timing

### Usage

```tsx
import { ToolCallLens, type ToolCall, type ToolCallNote } from "@/components/ui/tool-call-lens";

// One entry per call: when it ran, how long it took, how it ended
const calls: ToolCall[] = runs.map((r) => ({
  t: r.startedAt,
  ms: r.durationMs,
  outcome: r.error ? "error" : r.denied ? "denied" : undefined, // slow or OK from slowAfter
  tool: r.tool,
}));

const notes: ToolCallNote[] = [
  { from: Date.UTC(2026, 11, 11, 3), to: Date.UTC(2026, 11, 11, 18), text: "Slack API rate-limited from 03:12 – 41 retries" },
];

export function ToolCalls() {
  return (
    <ToolCallLens
      title="Tool calls"
      subtitle="Support agent"
      agent="support-agent"
      calls={calls}
      notes={notes}
      previousP95={302}
      slowAfter={400}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| calls | `ToolCall[]` |  | Every call – { t, ms, outcome?, tool? }: when it ran (ms), how long it took, how it ended and which tool it was |
| outcome | `"ok" \| "slow" \| "error" \| "denied"` |  | On a call: how it ended – left out, it is slow from slowAfter on, else OK |
| slowAfter | `number` |  | From how many ms a call without an outcome counts as slow – 500 by default |
| title / subtitle | `string` |  | The card's title and whose calls they are – "Tool calls" by default |
| agent | `string` |  | The agent's id – its pixel mark sits next to the title and to what it writes |
| start / end | `number` |  | The period shown, as timestamps in ms – the first and last call when left out |
| previousP95 | `number` |  | The p95 of the period before, ms – for the change next to the big number while nothing is marked |
| notes | `ToolCallNote[]` |  | What the agent knows about stretches of time, each { from, to, text } – said when a marked window covers most of one |
| explain | `(w: ToolCallWindow) => string \| null` |  | Say it yourself: gets the window's calls, p50, p95, usual p95 and errors – return nothing to fall back on the notes |
| intro | `{ from: number; to: number }` |  | A window that opens by itself once, after the calls have come in |
| ranges | `ToolCallRange[]` |  | The periods on the switch, each { id, label, long? } – 24h, 7d and 30d by default |
| range / onRangeChange | `string / (id: string) => void` |  | The picked period and what happens when another is picked – uncontrolled when left out |
| timeZone | `string` |  | The zone for times on the axis and in the window – the viewer's by default |
| className | `string` |  | An extra class on the root |

### Accessibility

- The chart is one group with a sentence: how many calls, the p95 and the errors – and how to mark a window
- Enter on the chart marks a window and focuses its start; its two edges are sliders – arrow keys move them, Shift moves further, Home and End go to the ends, Esc clears
- What the agent writes is read out once it is done, not letter by letter
- The period switch is a radio group; the result tags are toggle buttons with aria-pressed
- The rolling digits are hidden from screen readers; every number is also read as words
- Colors only add to the words – every tag names its result and has its own icon

### Motion

- On load the calls come in from left to right
- While a window is dragged, the p95, the tags and the numbers roll to their new values
- Once it is let go, the agent's mark twinkles and it writes its line; the room for the line is kept, so nothing moves
- The handles grow a little on hover
- Reduced motion shows the calls and the intro window at once and writes the line in one go

### Responsive

- The chart keeps its height and fills the card's width; the bars get thinner on narrow cards
- Narrow: fewer time labels, smaller latency labels, and the agent's line takes two lines
- Below 420px the subtitle goes and the three numbers stack as rows
- The chart works by touch – drag to mark, drag the edges or the window itself
- Numbers and units stay in reading order in right-to-left pages; time always runs left to right
- Follows dark mode when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass every call – it draws on a canvas, so thousands stay smooth
- Leave outcome out for calls that simply worked; set slowAfter to your own budget
- Pass previousP95 for the same length of time just before, so the change means something
- Inside a window the change is against the usual p95 – the middle of many short stretches outside it – so one burst doesn't skew it
- Write notes from your incident log or traces – a note is said when a window covers most of it

### Requirements

- React 19

Related: tool-call-card, trace-waterfall, latency-range, agent-timing
