# Handoff Request (Pro)

A conversation your agents handed to a person – who is waiting and for how long, the agents that tried, and one button to take it over and hand it back

- Page: https://www.affectui.com/components/handoff-request
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/handoff-request.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/handoff-request-clean.json` (needs the Pro access key) – lands as `handoff-request-clean.tsx`, import from `@/components/ui/handoff-request-clean` – its docs: `handoff-request-clean.md`
- Import: `@/components/ui/handoff-request`

### When to use

- A support inbox or agent console where agents hand conversations to people when they get stuck – one card per person waiting
- Showing who is waiting and for how long, so the longest wait gets picked up first
- When a person should be able to take a conversation over in one click and give it back to the agents when they are done

### When not to use

- The full conversation with its messages – use a chat or AI Chat component and show this card above it
- An agent asking you to approve a single action – use Approval Gates or Confidence Gate
- Handoffs between agents themselves – use Agent Handoff or Handoff Relay

### Usage

```tsx
import { HandoffRequest, type HandoffAgent } from "@/components/ui/handoff-request";

const agents: HandoffAgent[] = [
  { id: "claude", name: "Claude", logo: <ClaudeLogo /> },
  { id: "chatgpt", name: "ChatGPT", logo: <OpenAILogo /> },
  { id: "triage", name: "Triage" },
];

export function WaitingCard({ ticket }: { ticket: Ticket }) {
  return (
    <HandoffRequest
      customer={ticket.customer}
      topic="Billing"
      ticket={ticket.number}
      channel="Email"
      channelIcon={<GmailLogo />}
      waitingSince={ticket.escalatedAt}
      agents={agents}
      onTakeOver={() => api.assign(ticket.id)}
      onHandBack={() => api.release(ticket.id)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| customer | `string` |  | The person waiting – the card's heading |
| topic | `string` |  | What it is about – the blue tag, "Support" by default |
| icon | `ReactNode` |  | The tag's glyph – a chat bubble by default |
| ticket | `string \| number` |  | The ticket number – shown as #2846 in light gray next to the clock |
| channel | `string` |  | Where the conversation happens – "Live chat" by default |
| channelIcon | `ReactNode` |  | A small logo before the channel, e.g. Gmail's – a gray chat bubble by default |
| waitingSince | `number \| Date` |  | When the agents asked for a person – the clock counts from here, by the second |
| agents | `HandoffAgent[]` |  | { id, name, logo?, color? } – the agents that tried; up to four circles, then +N; without a logo an agent's pixel mark |
| taken / defaultTaken | `boolean` |  | Taken over – controlled or uncontrolled |
| onTakeOver | `() => void \| Promise` |  | "Take over" was pressed – a promise shows "Joining" until it settles |
| onHandBack | `() => void \| Promise` |  | "Hand back" was pressed – a promise shows "Leaving" until it settles |
| className | `string` |  | An extra class on the root |

### Accessibility

- The card is a group named by the person waiting; the button's name says what it does – "Take over the live chat with Tyler Brooks", "Hand Tyler Brooks back to the agents" – and it is busy while joining or leaving
- The ticking clock is hidden from screen readers; they read "Waiting for 3 minutes" or "With you for 1 minute" instead, which changes once a minute
- The agents read out as "Tried by Claude, ChatGPT, Gemini and Triage"; taking over or handing back – and when either fails – is announced in a polite live region
- The ticket reads "Ticket #2846"; the logos' tooltips are for the mouse only, their names are already in the text
- A focus ring shows only for the keyboard

### Motion

- Taking over: the button shows "Joining" with a spinner, then turns from black to a quiet white "Hand back" without changing its width; your mark slides into the front of the stack and twinkles, the agents' logos fade back and the clock switches from "Waiting" to "With you"
- Handing back runs the same way backwards, with "Leaving" in between
- A new person blurs in where the last one was – name, then channel, then ticket
- Hovering a logo lifts it a little and shows the name above; only the circle inside moves, so a pointer at its lower edge doesn't make it flicker
- Reduced motion turns all of it off

### Responsive

- 360px wide, narrower in a smaller box
- Long names, topics and channels end in …; the clock, the ticket and the button always stay whole
- When it gets tight the ticket goes first, then the channel's name – its logo, the clock and the button stay; on touch screens the button's hit area is 44px tall
- Mirrors in RTL
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"; the logo circles turn dark and dark logos light

### Notes for AI

- Use it when an agent escalates a conversation to a person; set waitingSince to the moment it escalated
- Put the agents that worked on it in agents, in the order they tried
- Keep topic to one or two words ("Billing", "Refund") and channel to the medium ("Email", "Live chat")
- Return the assign / release request from onTakeOver and onHandBack, so the card shows the joining and leaving states
- Pass a logo for model makers (Claude, OpenAI, Gemini); leave it out for your own agents so they get their pixel mark

### Requirements

- React 19

Related: agent-handoff, handoff-relay, approval-gates, agent-group
