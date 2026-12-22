# Agent Group (Pro)

A lead agent and its subagents as a small pill of logos that unfolds into the group – what each one was handed, who is at work and the last message between them

- Page: https://www.affectui.com/components/agent-group
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-group.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-group-clean.json` (needs the Pro access key) – lands as `agent-group-clean.tsx`, import from `@/components/ui/agent-group-clean` – its docs: `agent-group-clean.md`
- Import: `@/components/ui/agent-group`

### When to use

- A lead agent that splits a job and hands the parts to subagents – shown as a small pill of logos in a header, a list or a side panel
- Watching a group of agents work through a job live: who got which task, who is at it right now, who has reported back
- When the group should stay out of the way until someone wants it: one click unfolds the lead, its subagents and the last message between them

### When not to use

- A deep tree of agents and sub-agents with their tools and context – use Agent Crew or Agent Org Chart
- Every message agents send each other, in order – use Agent Mailroom or Handoff Relay
- One task worked through step by step – use Agent Task Card

### Usage

```tsx
import { AgentGroup, type GroupAgent, type GroupMessage } from "@/components/ui/agent-group";

const lead: GroupAgent = { id: "claude", name: "Claude", logo: <ClaudeLogo /> };

const agents: GroupAgent[] = [
  { id: "grok", name: "Grok", logo: <GrokLogo />, task: "Pull competitor prices", state: "done" },
  { id: "chatgpt", name: "ChatGPT", logo: <OpenAILogo />, task: "Check the plan names", state: "working" },
  { id: "cursor", name: "Cursor", logo: <CursorLogo />, task: "Wire the yearly toggle", state: "queued" },
];

const message: GroupMessage = { from: "grok", to: "claude", text: "Done – 14 prices, 3 changed this week" };

export function PricingLaunch() {
  return <AgentGroup title="Pricing launch" lead={lead} agents={agents} message={message} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | What the group works on – the open card's heading |
| lead | `GroupAgent` |  | The agent that leads and hands the work out – first in the pill, on top of the open card |
| agents | `GroupAgent[]` |  | { id, name, logo?, color?, task?, state? } – the subagents, one row each on the line from the lead |
| task | `string` |  | What the lead handed this subagent – shimmers while it works |
| state | `"queued" \| "working" \| "done"` |  | "queued" by default – a dashed ring and a faint row, a turning arc, or a check |
| logo / color | `ReactNode / string` |  | The agent's logo in a circle – white, dark in dark mode; without it its pixel mark, in color if given |
| message | `{ from, to, text }` |  | The last message between them – a handoff from the lead or a subagent reporting back; it blurs in when it changes. An id outside the group (a person, a tool) shows as written |
| max | `number` |  | Logos in the folded pill before "+N", the lead's included – 4 by default (2–6) |
| open / defaultOpen | `boolean` |  | Shown open – controlled or uncontrolled |
| onOpenChange | `(open) => void` |  | The group was opened or folded – by the pill, ✕, a click on the card or Escape |
| className | `string` |  | An extra class on the root |

### Accessibility

- The folded pill is one button with aria-expanded; its name says the job, who leads how many subagents, how many are at work and done, and "Show the group"
- Open, the card is a group named by its title; ✕ folds it and so does Escape anywhere inside – focus moves to ✕ on opening and back to the pill on folding
- Each subagent reads out its name, its state and its task; the logos and status icons are hidden from screen readers
- The message reads "Last message, from Grok to Claude: …"; the full text is its tooltip when it ends in …
- ✕ has a 44px touch target, larger than the 28px it shows
- The state is never color alone – queued, at work and done each have their own icon; a focus ring shows only for the keyboard

### Motion

- Unfolding is one shared morph: the white shape grows from the pill to the card while every logo flies from the stack to its place – the lead's to the top, each subagent's to its row – fading straight to its own opacity, faint for the queued ones
- What only the open card has – the title, the line, the tasks, the status icons, the message – blurs in; the subagents that weren't in the pill blur in at their rows
- Folding runs it backwards: the card's contents stay inside the shrinking shape and the logos fly back into the pill
- While a subagent works its task shimmers and its arc turns; a new status pops in, a new message blurs in
- Reduced motion turns all of it off – the card just switches

### Responsive

- Open 340px wide, narrower in a smaller box; the pill is as wide as its logos
- The card grows around the pill – give it room, or put it where it can open over the page
- Long titles, names, tasks and the message end in …; the at-work tag and the status icons always stay
- More than eight subagents scroll inside the card, with a soft edge at the bottom; the list can be focused and scrolled with the arrow keys
- A group without subagents yet shows only its head: "Claude has no subagents yet"
- Mirrors in RTL – the line, the arrow in the message and the corners
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"; the logo circles turn dark and dark logos light

### Notes for AI

- Set the lead to the agent that plans and delegates, and agents to the subagents it hands work to
- Give each subagent its task in a few words, in the imperative ("Pull competitor prices")
- Move state from queued to working when a subagent starts and to done when it reports back
- Make message the latest handoff or report-back, short and specific – what was asked or what came out
- Pass a logo for model makers (Claude, OpenAI, Gemini, Grok, Cursor); leave it out for your own agents so they get their pixel mark

### Requirements

- React 19

Related: agent-crew, agent-task-card, handoff-relay, agent-mailroom
