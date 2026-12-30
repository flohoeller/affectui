# Agent Vitals (Pro)

Small health cards for your agents: a score on a colored scale or dial, and key numbers as rings, gauges or bars that show how much of each limit is used

- Page: https://www.affectui.com/components/agent-vitals
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-vitals.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-vitals-clean.json` (needs the Pro access key) – lands as `agent-vitals-clean.tsx`, import from `@/components/ui/agent-vitals-clean` – its docs: `agent-vitals-clean.md`
- Import: `@/components/ui/agent-vitals`

### When to use

- At the top of an agent's page or a dashboard, to show in a second how the agent is doing
- Numbers that have a limit or a goal – tokens, budget, context, tasks a day
- Several small cards next to each other, each leading to its own details

### When not to use

- A number without a limit, or one that is about its change – use Stat Card
- How a number moved over time – use KPI Chart or Trend Chart
- Which of several agents is failing, and when – use Agent Health Card

### Usage

```tsx
import { AgentScore, AgentVitals } from "@/components/ui/agent-vitals";

export function Health({ agent }) {
  return (
    <>
      <AgentScore title="Agent Health" score={agent.health} href={`/agents/${agent.id}`} />
      <AgentVitals
        title="Limits"
        view="bars"
        vitals={[
          { id: "context", label: "Context", value: 72, max: 100, unit: "%" },
          { id: "budget", label: "Budget", value: 31, max: 50, format: (n) => `$${Math.round(n)}` },
          { id: "tools", label: "Tool calls", value: 148, max: 200 },
        ]}
      />
    </>
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | Both cards: the line at the top |
| href | `string` |  | Both cards: makes the whole card a link and shows the arrow |
| onOpen | `() => void` |  | Both cards: makes the whole card a button; together with href it runs on the click |
| className | `string` |  | Both cards: an extra class on the root |
| score | `number` |  | AgentScore: the score, from 0 to max – higher is better |
| max | `number` | `10` | AgentScore: the best score there is |
| view (AgentScore) | `"scale" \| "dial"` | `"scale"` | AgentScore: four colored zones with a marker, or an arc with a knob |
| children | `ReactNode` |  | AgentScore: a short sentence next to the dial, up to three lines |
| vitals | `Vital[]` |  | AgentVitals: { id, label, value, max, unit?, format?, tone? } – the drawing is full once value reaches max |
| view (AgentVitals) | `"bars" \| "gauges" \| "rings"` | `"bars"` | AgentVitals: how the shares are drawn; rings show the first three, the first one outside |
| total | `{ label, value, unit?, format? }` |  | AgentVitals with rings: the number the others add up to, above them |
| vitals[].tone | `"blue" \| "amber" \| "green" \| "pink" \| "purple" \| "orange" \| "red"` |  | By default each number gets its own, in this order |
| vitals[].format | `(n: number) => string` |  | How the number is written; short by default, e.g. 1.2M |

### Keyboard

- Tab: Goes to the card when it has href or onOpen; Enter opens it, Space too with onOpen

### Accessibility

- With href the card is a link, with onOpen a button, otherwise plain content
- Every number is read out with its limit and unit, e.g. "72 of 100 %"; the drawings are hidden from screen readers
- While a number counts up, screen readers only get the final one
- Changes are not announced, so live values don't interrupt
- A focus ring shows only for the keyboard

### Motion

- The lines are drawn and the numbers count up when the card appears; a new value moves on from the old one
- Pointing at a number fades the others, in the text and in the drawing
- Reduced motion shows every value at once

### Responsive

- Fills its box – about 360px fits four numbers, 220px a scale
- In a narrow card four gauges or bars stand two by two, and the numbers next to rings wrap
- Long titles and labels end in … and show in full on hover
- The final number holds the room while it counts, so nothing beside it moves
- Mirrors in RTL – the scale and the dial keep running from left to right
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give every vital a real limit or goal as max – without one the drawing means nothing
- Two to four vitals per card, labels of one or two words
- The score is good when high; turn a number that is good when low around first, or show it as a vital
- Pass raw numbers and let the card write them; use format for money
- Put cards of the same width side by side – they are equally high
- Keep red for something that is wrong

### Requirements

- React 19

Related: agent-health-card, stat-card, usage-meter, kpi-chart
