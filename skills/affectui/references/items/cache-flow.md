# Cache Flow (Pro)

Where an assistant's requests go – from each source through a semantic cache, straight to an answer or on to a model – with the hit rate and what every path carries

- Page: https://www.affectui.com/components/cache-flow
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/cache-flow.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/cache-flow-clean.json` (needs the Pro access key) – lands as `cache-flow-clean.tsx`, import from `@/components/ui/cache-flow-clean` – its docs: `cache-flow-clean.md`
- Import: `@/components/ui/cache-flow`

### When to use

- An assistant or API behind a semantic cache, and you want to show how much it answers itself and what still reaches a model
- Making the case for a cache: the hit rate against the period before, and how few requests a second the models still see
- A live view of where requests go – from each source through the cache to a model and on to an answer or an error

### When not to use

- Where the tokens of a single run go – use Token Flow
- Which model a request goes to by rules – use Model Router
- A fast model first and a large one for what it isn't sure of – use Model Cascade
- Where the money of a run goes – use Cost Waterfall

### Usage

```tsx
import { CacheFlow, type CacheModel, type CacheSource } from "@/components/ui/cache-flow";

const sources: CacheSource[] = [
  { id: "intercom", name: "Intercom", logo: <IntercomLogo />, rate: 210, hitRate: 0.742 },
  { id: "slack", name: "Slack", logo: <SlackLogo />, rate: 58, hitRate: 0.611 },
  { id: "api", name: "API", rate: 169, hitRate: 0.468 },
];

const models: CacheModel[] = [
  { id: "fast", name: "Fast model", share: 0.72, errorRate: 0.006 },
  { id: "large", name: "Large model", share: 0.28, errorRate: 0.021 },
];

export function SupportCache() {
  return (
    <CacheFlow
      title="Semantic cache"
      subtitle="Support assistant"
      agent="support-assistant"
      sources={sources}
      models={models}
      previousHitRate={0.606}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| sources | `CacheSource[]` |  | Where requests come from – each its own band and chip |
| id / name / logo | `string / string / ReactNode` |  | On a source: its id, its name and its logo on the tag and chip |
| rate | `number` |  | On a source: requests a second – the band is as wide as its traffic |
| hitRate | `number` |  | On a source: the share answered from the cache, 0–1 |
| models | `CacheModel[]` |  | The models that take what the cache can't answer |
| share | `number` |  | On a model: its share of the misses, 0–1 – evened out to add up to 1 |
| errorRate | `number` |  | On a model: the share of its calls that fail, 0–1 – the red path to Errors |
| title / subtitle | `string` |  | The card's title and whose traffic it is – "Semantic cache" by default |
| agent | `string` |  | The assistant's id – its pixel mark sits next to the title |
| previousHitRate | `number` |  | The hit rate of the period before, 0–1 – for the change next to the big number |
| ranges | `CacheRange[]` |  | The periods on the switch, each { id, label, long? } – 24h, 7d and 30d by default |
| range / onRangeChange | `string / (id: string) => void` |  | The picked period and what happens when another is picked – uncontrolled when left out |
| className | `string` |  | An extra class on the root |

### Accessibility

- The drawing is one image with a sentence: the hit rate, each source's requests a second, what goes to a model and what fails
- The period switch is a radio group – arrow keys move between periods, only the picked one is in the tab order
- The source chips are toggle buttons with aria-pressed; following one changes the sum below to its numbers
- The rolling digits are hidden from screen readers; every number is also read as words
- Colors only add to the words – every node is named and the errors say Errors

### Motion

- Every path is a band of quiet blocks; packets of brighter blocks glide along it, slowly – more and brighter where more goes through
- On the way past a model, the blocks of the failing share turn red
- Following a source fades the others; hovering a path shows what it carries
- The hit rate and the sum roll to their new values when the period or source changes
- Stops while the card is off screen or the tab is hidden; reduced motion leaves the blocks still

### Responsive

- The drawing keeps its height and fills the card's width; the columns spread out with it
- Narrow: the tags show only their icon, only the cache keeps its name – the chips below name the sources
- Below 420px the subtitle goes and the three numbers stack as rows
- Long names end in … on tags, chips and in the hover card; a chip shows its full name on hover
- Numbers and units stay in reading order in right-to-left pages; the drawing always flows left to right
- Follows dark mode when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass rates per second and hit rates per source for the picked period – the component works out every path from them
- Pass every source and model – past six sources the smallest go together as "N others", past four models likewise, so every node keeps room for its tag
- Pass previousHitRate for the same length of time just before, so the change means something
- Model shares are evened out – pass what you measured, they don't have to add up exactly

### Requirements

- React 19

Related: token-flow, model-cascade, model-router, cost-waterfall
