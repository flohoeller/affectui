# Computer Use (Pro)

An agent working in a browser while you watch – its cursor glides from field to field, the step it is on shimmers below, and Take over hands you the screen

- Page: https://www.affectui.com/components/computer-use
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/computer-use.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/computer-use-clean.json` (needs the Pro access key) – lands as `computer-use-clean.tsx`, import from `@/components/ui/computer-use-clean` – its docs: `computer-use-clean.md`
- Import: `@/components/ui/computer-use`

### When to use

- Letting people watch an agent that works in a browser or on a desktop – it clicks, types and picks, step by step
- A computer-use or browser agent product, an AI QA tool or an assistant that fills in forms on someone's behalf
- Giving people a way to step in: Take over pauses the agent, Hand back lets it carry on

### When not to use

- Several people or agents working in one document – use Agent Cursors
- An agent that only asks before risky actions, without a screen – use Approval Gates
- Correcting an agent's plan while it runs – use Agent Steering

### Usage

```tsx
import { ComputerUse, type UseStep } from "@/components/ui/computer-use";

const steps: UseStep[] = [
  { id: "open", label: "Open the setup", detail: "app.lumen.ai/setup", kind: "open" },
  { id: "name", label: "Type the company name", detail: "Lumen Labs", kind: "type" },
  { id: "next", label: "Continue", kind: "click" },
];

export function Session({ frame, at, x, y, clicks }: { frame: string; at: number; x: number; y: number; clicks: number }) {
  const [you, setYou] = useState(false);
  return (
    <ComputerUse
      agent={{ id: "browser", name: "Browser agent" }}
      model={{ name: "Opus 5.5", logo: <ClaudeLogo /> }}
      url="app.lumen.ai/setup"
      steps={steps}
      current={at}
      cursor={{ x, y, click: clicks }}
      control={you ? "you" : "agent"}
      onTakeOver={() => setYou(true)}
      onHandBack={() => setYou(false)}
    >
      {/* The page: a live screenshot of the agent's browser */}
      <img src={frame} alt="" />
    </ComputerUse>
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agent | `{ id?: string; name: string; color?: string }` | `{ name: "Browser agent" }` | The agent – its id sets its pixel mark, its name sits on the cursor; color tints the mark and the pointer |
| model | `{ name: string; logo?: ReactNode }` |  | The model it runs on, next to the agent's name, with its maker's logo in front |
| url | `string` |  | The page's address in the address bar |
| steps | `UseStep[]` |  | The steps: id, label, and optionally detail and kind (open, click, type, select, scroll, wait, check) for the icon |
| current | `number` |  | Index of the step running now – steps.length when all are done |
| status | `"running" \| "done" \| "failed"` | `"running"` | Running, finished, or stopped at the current step |
| cursor | `{ x: number; y: number; click?: number }` |  | Where the pointer is, in % of the page; a new click number presses it in |
| control | `"agent" \| "you"` | `"agent"` | Who has the screen – with you, the cursor fades back and the agent waits |
| onTakeOver | `() => void` |  | Shows Take over while the agent works |
| onHandBack | `() => void` |  | Shows Hand back while you have the screen |
| children | `ReactNode` |  | The page – a screenshot, an image or your own markup; it fills the window at 2:1 (16:10 in narrow cards) |
| title | `string` | `"Computer use"` | Read to screen readers as the section's name |
| className | `string` |  | Extra class on the outer element |

### Accessibility

- The badge is a polite live region: screen readers hear Working, You're in control, Done or Stopped
- All steps are in a list for screen readers, each with done, in progress, paused or stopped – on screen only the current one shows
- The cursor and its name tag are decorative and hidden from screen readers
- Take over and Hand back are real buttons with a keyboard focus ring; nothing is told by color alone

### Motion

- The cursor glides to its next target and presses in on every click; its name tag always sits at its corner
- While the agent works a light shimmers over the current step, and the line slides in anew with every step
- When the run ends the cursor fades out; with Take over it fades back to half
- The agent's pixel mark twinkles while it works
- With reduced motion the glide, press, shimmer and twinkle are off – the cursor moves straight to its place

### Responsive

- Under 420px the window turns 16:10, the step's detail is left out and the address bar keeps one dot
- Near the right edge the name tag may reach past the window, so it never leaves the cursor's corner
- Long agent, model, step and address names end in an ellipsis

### Notes for AI

- Drive it from your agent's events: on every action set cursor (in % of the page), raise cursor.click on clicks, and move current on
- Pass the page as children – a live screenshot of the agent's browser works best; the component draws the window, cursor and steps around it
- When people hand back, let the agent look at the page again and pick up at the first step that is still open – don't replay what they already did
- Duplicate step ids are shown once; current is clamped to the steps, and x and y to 0–100

### Requirements

- React 19

Related: agent-cursors, approval-gates, agent-steering, agent-handoff
