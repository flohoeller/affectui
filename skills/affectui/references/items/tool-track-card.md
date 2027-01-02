# Tool Track Card (Pro)

Every tool call of an agent as a two-line card that unfolds into a track per tool – calls run up to the now line, and each tool's logo lights up as its call lands

- Page: https://www.affectui.com/components/tool-track-card
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/tool-track-card.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/tool-track-card-clean.json` (needs the Pro access key) – lands as `tool-track-card-clean.tsx`, import from `@/components/ui/tool-track-card-clean` – its docs: `tool-track-card-clean.md`
- Import: `@/components/ui/tool-track-card`

### When to use

- An agent that works with several tools – GitHub, a terminal, Slack – shown as a small card in a chat, a list or a side panel
- Showing which tool it uses right now, what ran at the same time and what failed and was tried again
- When the details should stay out of the way until someone wants them: one click unfolds the tracks

### When not to use

- Several agents that hand work to each other – use Agent Swimlane Card
- What went into a call and what came back – use Tool Call Card
- Nested spans with their exact times and costs – use Trace Waterfall

### Usage

```tsx
import { ToolTrackCard, type TrackCall, type TrackTool } from "@/components/ui/tool-track-card";

const tools: TrackTool[] = [
  { id: "linear", name: "Linear", icon: <LinearLogo /> },
  { id: "github", name: "GitHub", icon: <GitHubLogo /> },
  { id: "terminal", name: "Terminal", icon: <TerminalLogo /> },
];

// Times are seconds into the run
const calls: TrackCall[] = [
  { id: "issue", tool: "linear", label: "Read issue", start: 0, end: 3 },
  { id: "edit", tool: "github", label: "Edit total.ts", start: 3.5, end: 7 },
  { id: "test", tool: "terminal", label: "Run tests", start: 7.5, end: 10, failed: true },
  { id: "fix", tool: "github", label: "Fix rounding", start: 11, end: 14, after: "test" },
  { id: "retest", tool: "terminal", label: "Run tests", start: 14.5, end: 17, retryOf: "test" },
];

export function CheckoutTask({ secondsIn, running }: { secondsIn: number; running: boolean }) {
  return <ToolTrackCard title="Fix Checkout Total" agent={{ id: "builder", name: "Coder" }} tools={tools} calls={calls} time={secondsIn} running={running} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | The task – the first line of the card, the same folded and open |
| agent | `TrackAgent` |  | { id, name?, color? } – who makes the calls; the pixel mark comes from the id, blue unless you set a color |
| tools | `TrackTool[]` |  | { id, name, icon?, color? } – one track each, top to bottom; without an icon the name's first letter leads the track, without a color one from the palette is used |
| calls | `TrackCall[]` |  | { id, tool, label, start, end?, failed?, retryOf?, after? } – one bar each, in seconds into the run; without an end it grows with the clock |
| failed | `boolean` |  | On a call: it ends in an error – it turns red once it's over and counts as failed |
| retryOf | `string` |  | On a call: the id of the failed call it tries again – it turns up once that one is over, with a line from it |
| after | `string` |  | On a call: the id of a call it follows from – it stays out of sight until that one is over |
| time | `number` | `0` | How far into the run it is, in seconds – also the Runtime |
| running | `boolean` | `false` | The card counts on from time by itself – set it to false once the run is over, then the card says Done |
| progress | `number` |  | 0–1 – without it the bar shows how much of the known work is behind "now" |
| span | `number` | `10` | How many seconds 312px of the tracks hold – a narrower card shows less time, not smaller bars |
| menu | `{ id, label, icon?, danger?, onSelect? }[]` |  | What the ⋯ button offers – without it there is no ⋯ button |
| open / defaultOpen | `boolean` |  | Shown open – controlled or uncontrolled |
| onOpenChange | `(open) => void` |  | The card was opened or folded – by a click, the title or Escape |
| className | `string` |  | An extra class on the root |

### Accessibility

- The folded card is one button with aria-expanded; its name says the task, how far it is and what it's on
- Open, the title is the button that folds it again; Escape inside the card folds it too, and focus stays on the toggle
- The calls are also there as a list for screen readers, each with its tool and its state
- Each tool's logo is a button that can be focused, so its name and number of calls come up by keyboard as well as on hover
- ⋯ opens a real menu: arrows move, Enter picks, Escape closes and gives focus back to ⋯
- A failure is also a number under the tracks, not only a color; a focus ring shows only for the keyboard

### Motion

- Where a call meets the "now" line it strikes: its tool's logo lights up with a small bounce and a ring runs out
- A running call fills in its tool's color, its edge strongest at the line and fading out to the left
- Once a call is over its edge runs outward one time and is gone; a failed one does so in red while the logo shakes
- The line from a failed call to its retry turns from gray to the tool's color as the retry starts
- Unfolding is one shared morph: the first line stays where it is, each logo flies to its track, the rest blurs in; folding runs it backwards
- When the run starts over, the tracks fade in anew instead of racing back
- Reduced motion: no morph, no rings, no sheen

### Responsive

- Full width up to 420px; narrow cards show less time at the same size
- Below 320px the details lose their icons, below 250px the progress bar goes and the % stays
- Long titles, names and labels end in …
- Mirrors in RTL, time still runs left to right
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give every call the id of its tool, and every tool its real logo – the logos lighting up are what makes the card
- Calls to one tool at the same time share its track as thinner bars without a label – up to three rows
- Set retryOf on a second try and after on the work a failure leads to, or they show up before the failure has happened
- Logos in one dark color need to follow the theme – use currentColor
- Live runs: add a call without an end when it starts and give it its end once it's over – a moment late is fine; keep running on while the agent thinks between two calls
- Set span so that three or four calls fit: 10 for a run of half a minute, 600 for one of an hour
- Keep labels to two or three words, and give every menu entry an icon

### Requirements

- React 19

Related: agent-swimlane-card, tool-call-card, tool-activity, agent-task-card
