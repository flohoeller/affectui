# Agent Task Card (Pro)

A task your agents work on as a two-line card that unfolds into live subtasks on a branching line, showing what each agent is doing and every retry

- Page: https://www.affectui.com/components/agent-task-card
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-task-card.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-task-card-clean.json` (needs the Pro access key) – lands as `agent-task-card-clean.tsx`, import from `@/components/ui/agent-task-card-clean` – its docs: `agent-task-card-clean.md`
- Import: `@/components/ui/agent-task-card`

### When to use

- A task that one or more agents work on – a launch, a migration, a research job – shown as a small card in a list, a board or a side panel
- Watching agents work through a task live: one subtask after the other, with what the agent is doing right now
- When the details should stay out of the way until someone wants them: one click unfolds the subtasks, priority, runtime and the agents

### When not to use

- Every step an agent takes while it works – use Agent Activity Log or Agent Island
- Many tasks side by side in columns – use Agent Board or Task Board
- A checklist people tick off themselves – the subtasks here only show what the agents do

### Usage

```tsx
import { AgentTaskCard, type TaskAgent, type TaskSubtask } from "@/components/ui/agent-task-card";

const agents: TaskAgent[] = [
  { id: "claude", name: "Claude", logo: <ClaudeLogo />, color: "#D97757" },
  { id: "codex", name: "Codex", logo: <OpenAILogo />, color: "#10a37f" },
];

const subtasks: TaskSubtask[] = [
  { id: "research", label: "Research competitor pricing", done: true, agent: "claude" },
  { id: "copy", label: "Write the plan copy", done: true, agent: "claude", retry: "Tone check" },
  {
    id: "build",
    label: "Build the pricing page",
    agent: "codex",
    working: true,
    progress: 0.4,
    activity: ["Scaffolding the plan cards", "Wiring the monthly / yearly toggle", "Running the type check"],
  },
  { id: "qa", label: "Run the QA pass", agent: "claude" },
];

export function PricingTask({ runtimeInSeconds }: { runtimeInSeconds: number }) {
  return (
    <AgentTaskCard
      title="Pricing Page"
      agents={agents}
      subtasks={subtasks}
      priority="urgent"
      status="in-progress"
      runtime={runtimeInSeconds}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | The task – one line in the folded card, the head of the open one |
| icon | `ReactNode` |  | The task's glyph – a filled hexagon by default |
| color | `string` |  | The glyph's color, on a soft square of the same color – blue by default |
| subtasks | `TaskSubtask[]` |  | { id, label, done?, agent?, working?, progress?, activity?, retry?, retries? } – one dot on the line each; the bar and its % come from them |
| agent | `string` |  | The id of the agent on a subtask – its logo ends the row |
| working | `boolean` |  | The agent is on it right now – a spinner turns on its dot and the row shimmers; subtasks after it that haven't started are faint |
| progress | `number` |  | How far the working subtask is, 0–1 – the bar counts it in, so it grows while the agent works |
| activity | `ReactNode[]` |  | What the agent is doing while it works – short lines that take turns in the row; without them the label shimmers |
| retry | `string` |  | Why a try failed – a gray reload icon in the row, read out to screen readers and shown as its tooltip; the line forks into the next lane there |
| retries | `number` |  | How many times it was tried again – from 2 on, the number stands next to the reload icon, which turns once for each new try |
| agents | `TaskAgent[]` |  | { id, name, logo?, color? } – up to three logos stacked in the folded card, all of them as gray chips with their name when open; without a logo the agent's pixel mark in its color |
| priority | `"urgent" \| "high" \| "medium" \| "low"` |  | "medium" by default – signal bars in its color and its name |
| runtime | `number` |  | How long the agents have worked on it, in seconds – 36 min 47 s, in the folded card and as the Runtime row |
| status | `"todo" \| "in-progress" \| "in-review" \| "done"` |  | "todo" by default – shown in the folded card when there is no runtime |
| menu | `{ id, label, danger?, onSelect? }[]` |  | What the ⋯ button offers – without it there is no ⋯ button |
| open / defaultOpen | `boolean` |  | Shown open – controlled or uncontrolled |
| onOpenChange | `(open) => void` |  | The card was opened or folded – by a click, the title or Escape |
| className | `string` |  | An extra class on the root |

### Accessibility

- The folded card is one button with aria-expanded; its name says the task, how far it is in %, the priority, the runtime (or status), the agents and "Show details"
- Open, the title is the button that folds it again; Escape inside the card folds it too, and focus stays on the toggle
- Subtasks are a plain list, not controls: no hover, no click; each reads out its state (done, in progress, not started), its agent and how often it was retried
- The changing activity lines are hidden from screen readers so they don't chatter; the progress is a labelled image
- ⋯ opens a real menu: arrows move, Enter picks, Escape closes and gives focus back to ⋯
- Colors only add to the words – priority is always written out; a focus ring shows only for the keyboard

### Motion

- Unfolding is one shared morph: the glyph, the title, the bar and its %, the priority's signal bars, the clock and every agent's logo fly from their place in the folded card to their place in the open one – the bar stays top right, the logos drop into their chips – while a copy of the old piece flies along and fades out
- What only the open card has – the subtasks, the row labels, the agents' names – blurs in; the card's height follows the same curve
- Folding runs the same morph backwards; a click in the middle of it starts from where things are
- The line draws itself down as the card opens; a finished subtask pops its dot and the bar slides on, red through yellow to green
- The subtask an agent is on gets a spinner on its dot and its activity lines blur in one after another with a shimmer; a sheen sweeps over the bar
- When a retry comes in, the reload icon turns once, the line runs on and fades out, the branch draws in, and the later dots fade out and back in on the new lane one after another
- Reduced motion turns all of it off – the card just switches

### Responsive

- Full width up to 380px; the title ends in … when the folded card gets narrow
- The open card grows downwards – give it room below, or put it in a list that can scroll
- Long subtasks, activity lines and agent names end in …; the reload icon and the logo always stay in the row
- Mirrors in RTL
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give each subtask the agent that does it, set working on the one it is on right now and done on the ones before
- Feed progress (0–1) for the working subtask if you know it, so the bar grows smoothly instead of in steps
- Give the working subtask two to four activity lines – what the agent is doing right now, with a logo or icon where it helps
- Set retry with a short reason ("Tone check", "2 type errors") when an agent had to try again, and retries once it tried more than once
- Keep subtask labels short and in the imperative ("Run the QA pass")
- Pass a logo for model makers (Claude, OpenAI, Gemini); leave it out for your own agents so they get their pixel mark

### Requirements

- React 19

Related: agent-task-queue, agent-board, agent-activity-log, project-card
