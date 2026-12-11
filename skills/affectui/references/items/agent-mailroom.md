# Agent Mailroom (Pro)

Incoming mail, chats and tickets sort themselves – a dispatcher agent reads each one and sends it down a line to the team on your board that takes it, or to you when unsure

- Page: https://www.affectui.com/components/agent-mailroom
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-mailroom.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-mailroom-clean.json` (needs the Pro access key) – lands as `agent-mailroom-clean.tsx`, import from `@/components/ui/agent-mailroom-clean` – its docs: `agent-mailroom-clean.md`
- Import: `@/components/ui/agent-mailroom`

### When to use

- An agent sorts incoming mail, chats and tickets to the teams and agents that take them, and you want to show where each one went
- Showing your teams as a board, with every sorted request on top of its column and the agent that took it
- Letting people open any request to read the message, who sent it, where it went and why

### When not to use

- One agent's own inbox of tasks to approve or answer – use Agent Inbox
- Work passed from one agent to the next by hand – use Agent Handoff
- A request moving through fixed steps until a decision – use Decision Pipeline

### Usage

```tsx
import { AgentMailroom, type MailroomMail, type MailroomTeam } from "@/components/ui/agent-mailroom";

const teams: MailroomTeam[] = [
  { id: "billing", name: "Billing", count: 9, agents: [{ id: "refunds", name: "Refunds" }, { id: "invoices", name: "Invoices" }] },
  { id: "support", name: "Support", count: 14, agents: [{ id: "access", name: "Account access" }, { id: "bugs", name: "Bug triage" }] },
];

const mail: MailroomMail[] = [
  { id: "m1", from: "Lena Park", subject: "Charged twice for March", source: { label: "Stripe", icon: <StripeLogo /> }, at: "1m", state: "routed", to: "refunds", why: "double charge", body: "My card was charged twice on March 3rd." },
  { id: "m2", from: "Tomás Ruiz", subject: "Reset link never arrives", source: { label: "Intercom", icon: <IntercomLogo /> }, at: "now", state: "reading" },
  { id: "m3", from: "Dana Okafor", subject: "Can we pause instead of cancel?", at: "now", state: "new" },
];

export function Mailroom() {
  return <AgentMailroom mail={mail} teams={teams} dispatcher={{ id: "dispatcher", name: "Dispatcher", role: "Sorts every request" }} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mail | `MailroomMail[]` |  | { id, from, subject, source?: { label, icon? }, at?, state?, to?, why?, body? } – every request, oldest first; state new sits in the inbox, reading is with the dispatcher, routing runs along the line to `to`, routed has landed; to is an agent id or "you"; body shows when the request is opened |
| teams | `MailroomTeam[]` |  | { id, name, color?, agents: { id, name }[], count? } – the columns of the board; count is how many requests the team had before the ones passed in |
| dispatcher | `{ id: string; name: string; role?: string }` | `{ id: "dispatcher", name: "Dispatcher", role: "Sorts every request" }` | The agent that reads and sorts – its pixel mark comes from the id |
| limit | `number` | `3` | How many requests the inbox shows – the rest are counted |
| title | `string` | `"Agent mailroom"` | Read to screen readers – the component shows no title row, put it under your own heading |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves through the requests in the inbox, the dispatcher, the You card and the columns
- Enter / Space: Opens the request in a window
- Esc: Closes the window and puts focus back on the request

### Accessibility

- A labelled group; every request is a button that opens a dialog with its message, sender, status, team and agent
- What the dispatcher is doing – reading, sending to an agent or asking you – is announced politely when it changes
- The window is a modal dialog labelled by the subject: focus moves into it, Tab stays inside, Esc and a click on the dimmed frame close it
- Lines, ports and the light running along them are decoration and hidden from screen readers

### Motion

- A request on its way: a light runs along the line from the dispatcher down into its team's column, then the card drops in and the ones under it glide down
- The dispatcher's mark twinkles while it reads, the subject shimmers and the status spins
- The window rises in softly while the frame behind it dims
- With prefers-reduced-motion everything simply appears

### Responsive

- Rows and cards keep a fixed height, so nothing jumps; long subjects, names and sources cut off with an ellipsis
- Narrower than 640px the dispatcher comes first, inbox, You and the columns stack below it, without lines
- The window dims the nearest positioned parent – give the box you put it in position: relative; on phones it follows the page as it scrolls
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass all requests each time with their current state – the component animates only what changed
- Move one request at a time from reading to routing to routed; the line lights up while it is routing
- Duplicate ids of requests, teams and agents keep their first entry
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon; people with the full 9-square mark

### Requirements

- React 19

Related: agent-handoff, agent-inbox, agent-workbench, decision-pipeline
