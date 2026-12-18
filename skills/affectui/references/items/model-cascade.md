# Model Cascade (Pro)

A fast model answers first, a large model takes what it isn't sure of and a person the rest – every request a square in the row where it stopped, with the cost saved

- Page: https://www.affectui.com/components/model-cascade
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/model-cascade.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/model-cascade-clean.json` (needs the Pro access key) – lands as `model-cascade-clean.tsx`, import from `@/components/ui/model-cascade-clean` – its docs: `model-cascade-clean.md`
- Import: `@/components/ui/model-cascade`

### When to use

- A cascade of models – a fast, cheap one answers first, a large one takes what it isn't sure of, a person takes the rest – and you want to show how much stops where
- Making the case for a cascade: what it costs per 1,000 requests and how fast it answers, against sending everything to the large model
- A live view of a pipeline that extracts, classifies or answers in bulk – invoices, tickets, leads – where every request is one square

### When not to use

- Picking one model per request by rules – use Model Router
- One request trying models until one answers – use Fallback Chain
- Where to set the threshold between a model and a person – use Confidence Gate
- Where the money of a single agent run goes – use Cost Waterfall

### Usage

```tsx
import { ModelCascade, type CascadeItem, type CascadeTier } from "@/components/ui/model-cascade";

const tiers: CascadeTier[] = [
  { id: "jev", name: "Jev", subtitle: "Typed extraction", tone: "blue", latencyMs: 0.4, costPer1k: 0.02 },
  { id: "large", name: "Large model", subtitle: "Reads the messy ones", tone: "purple", latencyMs: 2100, costPer1k: 9 },
  { id: "finance", name: "Finance team", subtitle: "Checks what's left", kind: "person", tone: "pink", latencyMs: 360000, costPer1k: 1400 },
];

const items: CascadeItem[] = [
  {
    id: "doc_2041",
    tier: "jev",
    source: { name: "Gmail", logo: <GmailLogo /> },
    title: "Invoice INV-2041 · Acme Supplies",
    text: "Total due $1,284.00 by Jan 12, net 30.",
    output: { name: "total", value: "$1,284.00" },
  },
  // … the latest requests, oldest first
];

export function InvoiceCascade() {
  return <ModelCascade items={items} tiers={tiers} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| items | `CascadeItem[]` |  | The latest requests, oldest first – the last one is the newest and is shown in the input card |
| tier | `string` |  | On an item: the id of the tier that settled it – every tier before it saw it too, for time and cost |
| title / text / source / output | `string / string / { name, logo? } / { name, value }` |  | What came in, where from, and the answer it got ("total: $1,284.00") – shown for the newest request |
| tiers | `CascadeTier[]` |  | The tiers in the order a request goes through them |
| name / subtitle | `string` |  | On a tier: its name and what it does here |
| kind | `"model" \| "person"` |  | On a tier: a model gets a pixel mark from its id, a person the full mark – "model" by default |
| tone | `"blue" \| "purple" \| "pink" \| "teal" \| "orange" \| "green"` |  | On a tier: its color – squares, mark, light and its answer's tag; picked in that order when left out |
| latencyMs / costPer1k | `number` |  | On a tier: how long one request takes and what 1,000 cost – a person's cost is shown per request |
| logo | `ReactNode` |  | On a tier: your own logo instead of the mark |
| baseline | `string` |  | The tier the sum compares against, as if it took everything – the last model tier by default |
| window | `number` |  | How many of the latest requests are shown and counted – 120 by default |
| className | `string` |  | An extra class on the root |

### Accessibility

- A polite live region says each request as it settles: who answered it and what
- Each tier's share is read as words – "86% of requests, 103 in all" – and its time and cost with what they mean
- The squares are drawn for the eye and hidden from screen readers; the numbers carry the same
- The rolling digits are hidden from screen readers; the sum is read as one sentence against the baseline
- Colors only add to the words – every tier is named and every answer carries the name of who gave it

### Motion

- A light runs along the connectors as far as a request goes; at each tier it reaches, it splits at the top of the gray box, runs round both sides and meets at the bottom while a soft tint fills the box
- The request's square slides in from the right and fades up in the tier where it stopped
- The input card's pieces change one after another – the old blur out and lift, the new blur in
- The tier that is reading twinkles its pixel mark; the shares and the sum roll to their new values
- Reduced motion turns all of it off – the new request and the numbers just appear

### Responsive

- Input on the left and the tiers stacked on the right from 640px of room; below that the input goes on top and the connectors run straight down
- Below 520px each tier's time and cost move under its name
- The strips keep their height – squares get smaller as the fullest strip fills, the same size in every tier so they compare
- Long titles, outputs and names end in …; the request's text is clamped to three lines
- Follows dark mode when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass the tier that finally settled each request – the component adds up time and cost of every tier before it
- Keep the tiers in the order requests go through them, cheapest first; put a person last
- Use real latency and cost per tier – the sum (cost per 1k, median time, saved) is only as true as these
- Keep window to what fits: 80–200 requests read well

### Requirements

- React 19

Related: confidence-gate, model-router, fallback-chain, cost-waterfall
