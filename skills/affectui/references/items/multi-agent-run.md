# Multi-Agent Run (Pro)

Several lead agents working on one goal at once, each with its own subagents on a line below it, in a list of fixed height that follows the newest work

- Page: https://www.affectui.com/components/multi-agent-run
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/multi-agent-run.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/multi-agent-run-clean.json` (needs the Pro access key) – lands as `multi-agent-run-clean.tsx`, import from `@/components/ui/multi-agent-run-clean` – its docs: `multi-agent-run-clean.md`
- Import: `@/components/ui/multi-agent-run`

### When to use

- One goal split between several lead agents, each handing work to its own subagents – a launch, a research run, a migration
- Watching parallel work come in live, in a chat, a side panel or a dashboard, without the layout growing around it
- When people should be able to stop the whole run with one button

### When not to use

- One lead with its subagents – use Agent Group
- Tasks with progress, priority and retries – use Agent Task Card
- Exact start and end times of each agent – use Agent Timing or Trace Waterfall

### Usage

```tsx
import { MultiAgentRun, type AgentRun } from "@/components/ui/multi-agent-run";

const runs: AgentRun[] = [
  {
    id: "pricing",
    title: "Pricing page",
    lead: { id: "claude", name: "Claude", logo: <ClaudeLogo /> },
    result: "Live on staging, all tests pass",
    agents: [
      { id: "grok", name: "Grok", logo: <GrokLogo />, task: "Pull competitor prices", state: "done" },
      { id: "cursor", name: "Cursor", logo: <CursorLogo />, task: "Wire the yearly toggle", state: "working" },
      { id: "qa", name: "QA agent", task: "Run the tests", state: "queued" },
    ],
  },
];

export function LaunchRun({ startedAt }: { startedAt: number }) {
  return (
    <MultiAgentRun
      title="Spring launch"
      runs={runs}
      state="running"
      startedAt={startedAt}
      stats={[{ label: "Tokens", icon: <TokensIcon />, value: "22.5k" }]}
      onStop={() => api.stop()}
      onRestart={() => api.restart()}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | The goal all of them work on |
| runs | `AgentRun[]` |  | { id, title, lead, agents, result? } – one lead with its subagents each; result replaces the line under the title once all of them are done |
| runs[].agents | `RunAgent[]` |  | { id, name, logo?, color?, task?, state? } – state is "queued" (default), "working" or "done"; without a logo an agent's pixel mark |
| state | `"running" \| "done" \| "stopped"` |  | How the whole run stands – "running" by default; stopped, agents at work show a stop mark |
| startedAt / endedAt | `number \| Date` |  | The clock counts between them, or up to now while it runs |
| stats | `{ label, value, icon? }[]` |  | Your own numbers next to the clock – two fit well |
| height | `number` |  | The list's height in px, 336 by default, at least 120 – more scrolls inside |
| onStop | `() => void` |  | "Stop" was pressed – without it there is no button while it runs |
| onRestart | `() => void` |  | "Run again" was pressed, once the run is over |
| className | `string` |  | An extra class on the root |

### Accessibility

- The card is a section named by its title; every lead is a button that says whether its subagents are shown
- Each subagent reads as one line – "Cursor, at work: Wire the yearly toggle"; logos, lines and status icons are hidden from screen readers
- When the list scrolls it can be focused and moved with the arrow keys, Page Up / Down, Home and End
- Moving the focus into the list stops it from following, so nothing scrolls away under the keyboard; the arrow button jumps back to the newest agents
- Only the end of the run is announced, not every step
- A focus ring shows only for the keyboard

### Motion

- A new lead slides open at the bottom in 280ms; then the line draws down and its subagents follow each other in, 45ms apart
- The list glides along to the newest agents, stops the moment you scroll up and follows again once you are back at the end
- Tasks at work shimmer and their status turns; the ring in the status tag turns as long as the run goes on
- Opened on a run with more than 60 subagents, what is already there stands still – only what comes later animates in
- Folding a lead closes its subagents and turns the arrow
- Reduced motion turns all of it off – the list jumps to the end instead of gliding

### Responsive

- 380px wide, narrower in a smaller box; the card's height never changes while agents come in
- Long titles, names and tasks end in … and show in full on hover
- On narrow cards the numbers at the bottom move together, then their icons go; more numbers wrap onto a second line
- Leads out of sight are skipped by the browser, so long runs scroll smoothly
- Mirrors in RTL
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"; the logo circles turn dark and dark logos light

### Notes for AI

- Use it when several leads work in parallel; for a single lead use Agent Group
- Keep ids stable between updates – a new id animates in as a new agent
- Append new leads at the end of runs; the list follows the end
- Keep tasks to three to five words and result to one short line
- Set state to "done" together with endedAt, so the clock stops at the right time
- Pass a logo for model makers (Claude, OpenAI, Gemini); leave it out for your own agents so they get their pixel mark

### Requirements

- React 19

Related: agent-group, agent-task-card, agent-tree, handoff-request
