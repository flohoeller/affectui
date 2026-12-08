# Token Forecast (Pro)

What your agents used week by week and where it's heading – the line turning pink once a model joined, and a fan of the likely and possible forecast

- Page: https://www.affectui.com/components/token-forecast
- Section: Components · Data display
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/token-forecast.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/token-forecast-clean.json` (needs the Pro access key) – lands as `token-forecast-clean.tsx`, import from `@/components/ui/token-forecast-clean` – its docs: `token-forecast-clean.md`
- Import: `@/components/ui/token-forecast`

### When to use

- Showing what your agents used week by week and where it's heading by the end of the period
- Making clear what drove a jump – a model or agent added, marked with its logo where it happened
- Planning a token budget: the forecast with its change on now, in a fan of the likely and the possible range

### When not to use

- Spend split by model or provider – use Model Usage
- One budget filling up against its limit – use Token Budget
- A single number with a small trend line – use KPI Chart

### Usage

```tsx
import { useState } from "react";
import { TokenForecast, type ForecastPoint } from "@/components/ui/token-forecast";

const points: ForecastPoint[] = [
  { label: "Week of Jul 6", value: 2_500_000, tick: "Jul" },
  { label: "Week of Jul 13", value: 2_550_000 },
  // … one point a week; the last one with a value is now
  { label: "Week of Oct 19", value: 7_400_000 },
  { label: "Week of Oct 26", forecast: 7_900_000, low: 7_750_000, high: 8_100_000, tick: "Nov" },
  // … the weeks still to come get a forecast and its likely range
];

export function Usage() {
  const [period, setPeriod] = useState("6m");
  return (
    <TokenForecast
      title="Agent Token Forecast 2026"
      periods={[{ id: "6m", label: "6 months" }, { id: "12m", label: "12 months" }]}
      period={period}
      onPeriodChange={setPeriod}
      points={points}
      events={[{ at: 6, label: "Claude added", logo: <ClaudeLogo /> }]}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` |  | The chart's name, top left |
| points | `ForecastPoint[]` |  | { label, value?, forecast?, low?, high?, tick? } – one per week; value for what was used, forecast for what's to come, low and high for a forecast week's likely range – the fan's inner part, the possible one twice as wide, tick for a label on the x-axis |
| events | `ForecastEvent[]` |  | { at, label, logo? } – what changed and at which point; a line from the top with the logo on a white tile, a card with the week and the growth since on hover or focus |
| periods | `{ id: string; label: string }[]` |  | The periods in the switch, top right – two or more, or no switch |
| period | `string` |  | The period shown – the first by default |
| onPeriodChange | `(id: string) => void` |  | Called with the period picked; pass the points for it |
| usedLabel | `string` |  | The first number's name – "This week" by default |
| forecastLabel | `string` |  | The second number's name – "Forecast" by default |
| likelyLabel | `string` |  | The fan's inner part in the tooltip – "Likely" by default |
| possibleLabel | `string` |  | The fan's outer part in the tooltip – "Possible" by default |
| unit | `string` |  | After the numbers – "tokens" by default |
| format | `(n: number) => string` |  | Formats every value – 7.4M, 980k by default |
| className | `string` |  | An extra class on the root |

### Keyboard

- Tab: The period switch, the chart, then each event's logo
- ← / →: Read the week before or after – on the chart
- Home / End: The first or the last week
- Esc: Hide the tooltip

### Accessibility

- The switch's options are buttons with aria-pressed
- Each event's logo is a button labelled with what changed, the week and the growth since; its card shows on focus too
- The chart is one focusable group; a polite live region reads the week focused – its value, the likely and the possible range, or the forecast
- A focus ring shows only for the keyboard
- The chart reads left to right in any page; the title and labels keep their own direction

### Motion

- The line draws from the left with the striped area under it, the pink part follows dot by dot, then the forecast and its fan sweep out
- The event logos drop in onto their lines; the dot at now pulses softly
- Switching the period plays it again; reduced motion shows it at once

### Responsive

- Fills its container's width; the plot is a fixed height, so nothing jumps when the period changes
- Below 440px the switch moves under the title and the numbers get less room; the number cards wrap to fewer columns
- Long titles and labels end in …, the full text on hover; numbers read 980k, 7.4M or 1.2B
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"
- The classic style puts it in one soft gray tray – the title and switch on it, the chart and the numbers on a white card – with a pill-shaped switch and badges and firmer type; the same behavior as the clean one

### Notes for AI

- Give every week a label, and a tick only where a new month starts
- Give low and high to the weeks still to come – they draw the fan, widening the further out it goes
- Keep event labels short – "Claude added" – and pass the company's logo as a small SVG

### Requirements

- React 19

Related: model-usage, token-budget, kpi-chart, trend-chart
