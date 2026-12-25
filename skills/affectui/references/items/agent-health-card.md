# Agent Health Card (Pro)

How reliably your agents run, as a two-line card with one strip of bars that splits into a strip per agent – with success rate, response time and what went wrong when

- Page: https://www.affectui.com/components/agent-health-card
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-health-card.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-health-card-clean.json` (needs the Pro access key) – lands as `agent-health-card-clean.tsx`, import from `@/components/ui/agent-health-card-clean` – its docs: `agent-health-card-clean.md`
- Import: `@/components/ui/agent-health-card`

### When to use

- Several agents that run all day – show at a glance whether they are doing well, and if not, which one isn't
- At the top of a dashboard or in a sidebar, folded to two lines until someone wants to know more
- To see whether a problem hit one agent or all of them at the same moment

### When not to use

- One failure in detail, with its cause and a way back – use Agent Incident Card
- What agents are working on right now – use Agent Monitor or Agent Fleet
- The steps of a single run – use Agent Swimlane Card

### Usage

```tsx
import { AgentHealthCard } from "@/components/ui/agent-health-card";

export function Health({ agents }) {
  return (
    <AgentHealthCard
      agents={agents.map((agent) => ({
        id: agent.id,
        name: agent.name,
        // One entry per half hour, the oldest first
        slots: agent.stats, // [{ time: 1766651400000, runs: 14, failed: 1, ms: 1200, note: "Gmail timed out" }, …]
      }))}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agents | `HealthAgent[]` |  | { id, name, slots, status?, color?, logo? } – the pixel mark comes from the id, unless you pass a logo |
| agents[].slots | `HealthSlot[]` |  | { time, runs, failed, ms?, note? } – one stretch of time, the oldest first; time in ms since 1970, ms is the average response time, note says what happened |
| agents[].status | `"healthy" \| "unstable" \| "failing"` |  | Read from the last three slots by default: failing from 10 % failed runs, unstable from 3 % |
| title | `string` |  | Written from the agents' states by default, e.g. "All agents healthy" or "Research agent is failing" |
| bars | `number` |  | How many bars a strip has – 40 by default, at most 120; older slots are left out, of the numbers too |
| open / defaultOpen | `boolean` |  | Controlled, or open at the start |
| onOpenChange | `(open: boolean) => void` |  | The card was opened or folded |
| className | `string` |  | An extra class on the root |

### Accessibility

- The two lines at the top are one button that says whether the card is open; Enter or Space opens and folds it
- Folded, the agents are out of reach for the keyboard and screen readers
- Tab goes to the strips: ← and → walk from bar to bar, ↑ and ↓ to the next agent at the same moment, Home and End to the ends, Esc lets go
- Each strip is a slider that says the time, how many runs failed and the note; the bar you are on stays the same when new ones come in
- A change of the title, such as an agent starting to fail, is announced; new bars are not
- The state is always a word too, never only a color
- A focus ring shows only for the keyboard

### Motion

- Opening, the one strip splits up and each agent's own strip glides down to its row, out of focus while it is fast and sharp when it lands
- Folding runs the same way back, a little faster; a click half-way turns it around from where it is
- A new bar grows in on the right while the others glide on by one
- Reduced motion switches at once, without any of it

### Responsive

- 360px wide, narrower in a smaller box – the bars share the width
- Long names and titles end in … and show in full on hover
- More than eight agents scroll inside the card; only the ones in sight are drawn
- Once the strip is longer than a day, dates join the times; with a bar per day only the dates show
- Pointing at a bar shows the same moment for every agent, with its time and note below; the text stays inside the card
- By touch, press a bar and slide along the strip; the page still scrolls up and down. It stays a moment after you let go
- Mirrors in RTL – time keeps running from left to right
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give every agent the same slots in time – they are lined up from the newest one back
- Keep each slot's time as it is once it is there: the bars are told apart by it
- Pass runs: 0 for a stretch without runs, don't leave it out
- Fill note only where something went wrong, in two to four words
- Pass times in ms, not seconds
- With many agents put the ones that need a look first – the card keeps your order

### Requirements

- React 19

Related: agent-incident-card, agent-swimlane-card, agent-monitor, agent-fleet
