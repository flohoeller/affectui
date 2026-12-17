# Confidence Gate (Pro)

Where to draw the line between what an AI decides on its own and what a person checks – every decision on a score scale, and a threshold you drag across them

- Page: https://www.affectui.com/components/confidence-gate
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/confidence-gate.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/confidence-gate-clean.json` (needs the Pro access key) – lands as `confidence-gate-clean.tsx`, import from `@/components/ui/confidence-gate-clean` – its docs: `confidence-gate-clean.md`
- Import: `@/components/ui/confidence-gate`

### When to use

- A model that makes the same kind of decision again and again – the intent of a support ticket, a field from a document, a yes or no – and you have to decide when it may act on its own
- Showing a team what a threshold costs and buys: how much runs by itself, how often that is right, and how many mistakes a person still catches
- A settings page or a review of a model, where someone tunes the threshold on real, recent decisions instead of a number in a config file

### When not to use

- One decision on its way through rules and actions – use Decision Loop
- The steps a single request goes through – use Decision Pipeline
- A person approving one action right now – use Approval Card
- Scores of a model over a test set – use Eval Scorecard

### Usage

```tsx
import { ConfidenceGate, type GateDecision } from "@/components/ui/confidence-gate";

const decisions: GateDecision[] = [
  {
    id: "t_4821",
    score: 0.97,
    correct: true,
    source: { name: "Intercom", logo: <IntercomLogo /> },
    title: "Charged twice for my order",
    text: "I see two payments of $38.00 for order #4821 on my card.",
    output: { name: "intent", value: "refund" },
  },
  // … the latest decisions, oldest first
];

export function IntentGate() {
  const [threshold, setThreshold] = useState(0.85);
  return (
    <ConfidenceGate
      decisions={decisions}
      model={{ id: "jev", name: "Jev", subtitle: "Reads the intent, typed" }}
      auto={{ label: "On its own", via: "Refund, reply or route" }}
      review={{ label: "Human review", via: "Support team" }}
      threshold={threshold}
      onThresholdChange={setThreshold}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| decisions | `GateDecision[]` |  | The latest decisions, oldest first – the last one is the newest and is shown in the input card |
| score | `number` |  | How sure the model was, 0 to 1 – picks the column of its square |
| correct | `boolean` |  | Known afterwards: whether the decision was right – a wrong one is a red square; leave it out while unknown |
| title / text / source / output | `string / string / { name, logo? } / { name, value }` |  | What came in, where from, and the model's typed answer ("intent: refund") – shown for the newest decision |
| model | `{ id?, name, subtitle? }` |  | The model that decides – its pixel mark comes from the id (or the name) |
| auto | `{ label, via?, logo? }` |  | Where a decision at or above the threshold goes – a blue bolt unless you pass a logo |
| review | `{ label, via?, logo? }` |  | Who looks at a decision below the threshold – a pink person mark unless you pass a logo |
| threshold / defaultThreshold | `number` |  | The line, controlled or uncontrolled – 0.85 by default, in steps of 0.01 |
| onThresholdChange | `(threshold) => void` |  | The line was dragged or moved with the keyboard |
| min | `number` |  | The lowest score on the scale – 0.5 by default; lower scores sit in the first column |
| window | `number` |  | How many of the latest decisions are shown and counted – 80 by default |
| className | `string` |  | An extra class on the root |

### Accessibility

- The threshold is a real range input over the chart: arrow keys move it by 0.01, Home and End jump to the ends, and its value says how much then runs on its own
- A focus ring shows on the threshold's value only for the keyboard
- A polite live region says each new decision, its score and where it went
- The numbers are read as plain text; the rolling digits are hidden from screen readers
- Colors only add to the words – the sides are named over the chart and on the two cards

### Motion

- A light runs from the input to the model, the new square slides into its column, then the light runs on to where it went
- The input card's pieces change one after another – the old blur out and lift, the new blur in
- The model's pixel mark twinkles while it decides and always finishes its wave
- Moving the threshold recolors the squares and rolls the numbers to their new values
- Reduced motion turns all of it off – the new decision and the numbers just appear

### Responsive

- Input, gate and the two ways out side by side from 760px of room; below that they stack and the connectors step aside
- Below 420px the two ways out stack too
- The chart keeps its height – squares get smaller as columns grow taller
- Long titles, outputs and labels end in …; the request's text is clamped to three lines
- Follows dark mode when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass only decisions of one kind of question – mixing intents and extractions makes the chart say nothing
- Set correct once you know it (a person checked it, or the customer replied) – Accuracy and Caught count only known outcomes
- Keep window to what fits: 50–150 decisions read well
- Store the threshold the user picks and use it where the decisions are actually routed – this component only shows and sets it

### Requirements

- React 19

Related: decision-loop, decision-pipeline, approval-card, eval-scorecard
