# Agent Island (Pro)

What an agent is doing right now as a small pill that changes shape with every step and opens into a panel with the last steps, Pause and Stop

- Page: https://www.affectui.com/components/agent-island
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/agent-island.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/agent-island-clean.json` (needs the Pro access key) – lands as `agent-island-clean.tsx`, import from `@/components/ui/agent-island-clean` – its docs: `agent-island-clean.md`
- Import: `@/components/ui/agent-island`

### When to use

- An agent that works on its own in the background – a coding agent, a browser agent, a research run – and you want one glance to say what it is doing right now
- The top of an app, a toolbar or a chat header, where it should take the room of a small pill and open only when someone wants the details
- Letting people pause or stop a run from wherever they are

### When not to use

- The full history of a run with every tool call – use Agent Activity Log or Trace Waterfall
- Several agents at once – use Agent Fleet or Running Now
- A run that waits for a person's yes before it goes on – use Approval Card or Permission Request

### Usage

```tsx
import { AgentIsland, type IslandStep } from "@/components/ui/agent-island";

const steps: IslandStep[] = [
  { id: "think", kind: "think", label: "Thinking about the logout bug" },
  { id: "search", kind: "search", label: "Searching for “session expired”", detail: "7 hits" },
  { id: "read", kind: "read", label: "Reading session.ts", detail: "212 lines" },
];

export function RunIsland({ progress, elapsed }: { progress: number; elapsed: number }) {
  const [paused, setPaused] = useState(false);
  return (
    <AgentIsland
      agent={{ id: "lumen", name: "Lumen" }}
      steps={steps}
      status={paused ? "paused" : "working"}
      progress={progress}
      elapsed={elapsed}
      onPauseChange={setPaused}
      onStop={() => cancelRun()}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| steps | `IslandStep[]` |  | { id, kind?, label, detail? } – the steps so far in order; the last one is the step the agent is on |
| kind | `"think" \| "search" \| "read" \| "edit" \| "run" \| "write" \| "tool"` |  | Picks the step's glyph in the panel – and its color while the agent is on it |
| label / detail | `string / string` |  | What the agent does ("Reading session.ts"), and a short fact on the right in the panel ("212 lines", "+12 −4") |
| agent | `{ id?, name, color? }` |  | The agent – its pixel mark comes from the id (or the name), in its color; blue by default |
| status | `"idle" \| "working" \| "paused" \| "done"` |  | Where the run stands – a ring, a pause, a check. "working" by default |
| progress | `number` |  | How far the run is, 0 to 1 – fills the ring; without it the ring spins |
| elapsed | `number` |  | How long the run has taken, in seconds – shown as 0:42 next to the ring |
| summary | `string` |  | What the pill says once the run is done – "Done" by default |
| open / defaultOpen | `boolean` |  | Shown as the panel instead of the pill – controlled or uncontrolled |
| onOpenChange | `(open) => void` |  | The pill or the panel's head was clicked, Escape was pressed or someone clicked outside |
| onPauseChange | `(paused) => void` |  | true for Pause, false for Resume – without it there is no Pause button |
| onStop | `() => void` |  | Stop was clicked – without it there is no Stop button |
| label | `string` |  | The word screen readers put before the agent's name – "Agent" by default |
| className | `string` |  | An extra class on the root |

### Accessibility

- The pill is a button with aria-expanded; its name says the agent, what it is doing and "Show details"
- In the panel the head is the button that closes it again; Escape and a click outside close it too, and focus goes back to the pill
- A polite live region says each new step and when the run is done
- Pause, Resume and Stop are plain buttons with their words; a focus ring shows only for the keyboard
- Colors only add to the glyphs and words – the state is always in text as well

### Motion

- The pill changes width to fit each new step with a small spring, while the old words blur out upwards and the new ones blur in
- Opening grows the same shape into the panel – the ring stays in its corner
- The ring fills as the run goes on and turns into a green check; the agent's pixel mark twinkles while it works and the current step shimmers
- A finished step's colored glyph fades into a grey check
- Reduced motion turns all of it off – the shape and the words just change

### Responsive

- The pill is as wide as its words, up to 360px or the room it has; long steps end in …
- The panel is 340px wide, narrower in a smaller container
- Three step rows at a fixed height, so the panel doesn't jump while steps come in
- It overlays what's below when it opens – give it a place at the top, like an island
- White in light mode, black in dark mode: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Add a step whenever the agent starts something new; keep labels short and in the present tense ("Reading session.ts")
- Use detail for one number or fact, not a sentence
- Set status to "done" with a summary of what came of the run; leave it a few seconds before you clear the steps
- Drive progress only if you know it – a spinning ring is better than a ring that lies

### Requirements

- React 19

Related: agent-activity-log, running-now, run-controls, computer-use
