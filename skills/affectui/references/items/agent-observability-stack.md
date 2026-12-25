# Agent Observability Stack (Pro)

What your agents are doing, one card at a time – handoffs, errors, subagents, context, health and spend, each strip opening into its own small live view

- Page: https://www.affectui.com/components/agent-observability-stack
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-observability-stack.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-observability-stack-clean.json` (needs the Pro access key) – lands as `agent-observability-stack-clean.tsx`, import from `@/components/ui/agent-observability-stack-clean` – its docs: `agent-observability-stack-clean.md`
- Import: `@/components/ui/agent-observability-stack`

### When to use

- A glance at what your agents are doing, in the space of one card – on a dashboard, a home screen or a landing page
- Several different signals that matter equally: a handoff, an error rate, limits, spend
- When each signal needs a small picture, not just a number

### When not to use

- Everything has to be in sight at once – use Agent Monitor or Agent Fleet
- Issues someone has to work through – use Agent Issue Stack
- One incident in detail, with a button to fix it – use Agent Incident Card

### Usage

```tsx
import { AgentObservabilityStack } from "@/components/ui/agent-observability-stack";

export function AgentSignals({ errorRate, spend }) {
  return (
    <AgentObservabilityStack
      label="What the agents are doing"
      signals={[
        {
          id: "errors",
          title: "Refund errors are climbing",
          value: "8.4%",
          agent: { id: "refunds", name: "Support agent" },
          facts: [{ icon: "alert", label: "41 failed runs" }],
          view: {
            type: "trend",
            points: errorRate, // [0.8, 1.1, 0.7, …]
            change: { at: 12, label: "Prompt v14" },
            measure: "Error rate",
            format: (v) => `${v}%`,
          },
        },
        {
          id: "spend",
          title: "Model spend",
          value: "$41.60",
          time: "Last 14 days",
          view: {
            type: "columns",
            series: [{ label: "Coding", color: "blue" }, { label: "Research", color: "pink" }],
            columns: spend, // [{ label: "Today", values: [24.1, 10.3] }, …]
            format: (v) => `$${v.toFixed(2)}`,
          },
        },
      ]}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| signals | `AgentSignal[]` |  | { id, title, value?, view, facts?, agent?, time?, icon?, color? } – one card each, in this order |
| signal.view | `SignalView` |  | What the open card shows: "lanes", "trend", "crew", "blocks", "limits", "health", "columns" or "custom" |
| signal.value | `string` |  | The figure on the right, as it should read |
| signal.facts | `{ icon?, label }[]` |  | Up to three small facts at the foot; icon is "time", "handoff", "alert", "agents", "tokens" or "runs" |
| signal.agent / time | `SignalAgent \| string` |  | On the right of the foot: whose signal it is with its pixel mark, or else a time |
| signal.color | `SignalColor` |  | The tile's color while the card is open – every view brings its own |
| autoPlay | `boolean` |  | Go on to the next signal by itself – on by default |
| interval | `number` |  | How long each signal stays open in ms – 4800 by default, 2000 at least |
| label | `string` |  | What the stack is called for screen readers |
| onChange | `(signal, index) => void` |  | Another signal opened |
| className | `string` |  | An extra class on the root |

### Accessibility

- One stop for Tab; the arrow keys go to the next and previous signal, Home and End to the first and last
- Going on by itself pauses while the pointer or the focus is on it, in a hidden tab and with reduced motion
- Title and figure are announced when you move by keyboard, never while it goes on by itself
- The charts are hidden from screen readers – title, value and facts should say what matters
- The windows on the charts need a pointer; they only add detail
- A focus ring shows only for the keyboard

### Motion

- The strip above opens into the card while the open one folds into the strip below; tile, title and figure stay where they are
- The tile turns from gray to its color while the card opens
- Each chart draws itself in under a second
- Pointing at a chart, the rest steps back and the window glides along
- Reduced motion switches at once and never goes on by itself

### Responsive

- 360px wide, narrower in a smaller box – tested down to 280px
- Its height never changes between signals; with one to three signals it is shorter, because there are fewer strips
- Long titles, names and labels end in …
- On touch screens a tap on a chart shows its window
- Only the cards in sight and their neighbors are on the page, so long lists stay quick
- Mirrors in RTL – the charts keep running from left to right
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Say what is happening in the title, in two to four words – not the name of the chart
- value is text: format it yourself ("8.4%", "$41.60", "2/3")
- Use the palette names for colors ("blue", "pink", "amber" …) – they follow the theme and dark mode
- lanes, crew and health show three rows at most, limits six, columns the last 30
- share in blocks is in percent, slots in health go from 0 to 1
- Four signals or more fill the whole stack

### Requirements

- React 19

Related: agent-issue-stack, agent-swimlane-card, agent-incident-card, agent-monitor
