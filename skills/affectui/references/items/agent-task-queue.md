# Agent Task Queue (Pro)

The jobs waiting for one agent as a stack of cards – what it is on, what comes next and how long each takes, opening into a list you can reorder

- Page: https://www.affectui.com/components/agent-task-queue
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-task-queue.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-task-queue-clean.json` (needs the Pro access key) – lands as `agent-task-queue-clean.tsx`, import from `@/components/ui/agent-task-queue-clean` – its docs: `agent-task-queue-clean.md`
- Import: `@/components/ui/agent-task-queue`

### When to use

- One agent that works through jobs one at a time – a support agent, an inbox agent, a research assistant – and you want to see what it is on and what comes next
- A sidebar, a dashboard corner or a chat panel where the queue should take little room at rest and open when someone wants the details
- Letting people steer the order: move a job up to run next or take it out before the agent gets to it

### When not to use

- Many workers pulling from one backlog, with throughput and failures – use Agent Queue
- Jobs waiting for a person to approve – use Approval Gates
- Issues your agents found or are working on, shown one at a time – use Agent Issue Stack

### Usage

```tsx
import { AgentTaskQueue, type QueueJob } from "@/components/ui/agent-task-queue";

const jobs: QueueJob[] = [
  {
    id: "refund",
    title: "Refund order #4821",
    text: "The parcel came back damaged. Check the return photos, refund $84.20 to the card and tell Arjun when it lands.",
    icon: <ReceiptIcon />,
    eta: 28,
    tools: 4,
  },
  {
    id: "late",
    title: "Reply about a late delivery",
    text: "Maya's order is three days late. Look up the carrier scan and answer with a new date and a 10% code.",
    icon: <MailIcon />,
    eta: 25,
    tools: 2,
  },
];

export function SupportQueue({ progress, elapsed }: { progress: number; elapsed: number }) {
  const [queue, setQueue] = useState(jobs);
  const [held, setHeld] = useState(false); // hold your runner while someone looks at the open list
  return (
    <AgentTaskQueue
      agent={{ id: "lumen", name: "Lumen" }}
      jobs={queue}
      progress={progress}
      elapsed={elapsed}
      done={7}
      onJobsChange={setQueue}
      onHoldChange={setHeld}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| jobs | `QueueJob[]` |  | { id, title, text?, icon?, eta?, tools? } – in order, the one the agent is on first |
| agent | `{ id?, name, color? }` |  | The agent in the head – its pixel mark comes from the id (or the name), in its color; blue by default |
| progress | `number` |  | How far the front job is, 0 to 1 – fills the ring; at 1 it turns into a check. 0 by default |
| elapsed | `number` |  | How long the front job has run, in seconds – shown next to the clock |
| done | `number` |  | Jobs done today, in the footer – the digits roll when it changes |
| open / defaultOpen | `boolean` |  | Shown as a list instead of a stack – controlled or uncontrolled |
| onOpenChange | `(open) => void` |  | Show all or Stack was clicked, or the stack itself |
| onJobsChange | `(jobs) => void` |  | The new order after Run next or Remove – without it the list is read-only |
| onHoldChange | `(held) => void` |  | True while someone points at the open list – hold the queue then; the footer reads "Paused while you look" |
| text | `string` |  | What the job is about – two lines, the rest ends in … |
| icon | `ReactNode` |  | A small glyph for the kind of job, drawn in currentColor – shown before the title while it waits |
| eta / tools | `number / number` |  | How long it takes in seconds, and how many tool calls – with a clock and a wrench in the card's foot |
| label | `string` |  | The name screen readers give the queue – "Queue" by default |
| className | `string` |  | An extra class on the root |

### Accessibility

- A section named by the agent, with the jobs as an ordered list – in the stack only the front card is read, the rest is hidden until it opens
- Show all is a button with aria-expanded pointing at the list
- A polite live region says which job the agent is on and when it is done; the counts have their full wording for screen readers
- Run next and Remove are labelled with the job's title ("Remove Update a shipping address"); they show on hover and on keyboard focus, and always on touch
- Times and tool calls have a title with the full wording; a focus ring shows only for the keyboard

### Motion

- Show all fans the same cards out of the stack into a list – it only grows downwards, so the head stays where it is
- The ring fills as the job goes on; when it's done the ring gives way to a soft green disc and the check draws in
- A finished card lifts up and fades while the next one moves to the front; a new job fades in at the back
- The waiting and done counts roll digit by digit, "Working now" shimmers and the agent's pixel mark twinkles while it works
- Reduced motion turns all of it off – cards jump to their places

### Responsive

- Up to 360px wide, narrower in a smaller container
- Fixed card heights – titles stay on one line and the text at two, so nothing jumps between short and long jobs
- On touch screens Run next and Remove are always shown in the open list
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Keep jobs in the order the agent runs them; the first one is the one it's on
- Drive progress and elapsed from the agent's run; at 1 wait a beat (about a second) before you take the job out, so the check is seen
- Pass onHoldChange and stop starting new jobs while it's true
- Titles are short actions ("Refund order #4821"); the text says who it's for and what the agent will do

### Requirements

- React 19

Related: agent-queue, agent-issue-stack, approval-gates, run-controls
