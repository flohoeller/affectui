# Model Fit (Pro)

Which local open-weight models run on your machine – how much memory each needs, and switching the quantization recolors which ones fit

- Page: https://www.affectui.com/components/model-fit
- Section: Components · Data display
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/model-fit.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/model-fit-clean.json` (needs the Pro access key) – lands as `model-fit-clean.tsx`, import from `@/components/ui/model-fit-clean` – its docs: `model-fit-clean.md`
- Import: `@/components/ui/model-fit`

### When to use

- Showing which local, open-weight models run on someone's machine before they download one
- Comparing quantizations (Q4, Q5, Q8, F16) and how much memory each model needs at each
- A model library, a desktop app for local models or a hardware page that answers "will this run on my laptop?"

### When not to use

- Picking one model to chat with – use Model Picker
- Showing how requests are sent between hosted models – use Model Router
- Spend or tokens used by hosted models over time – use Model Usage

### Usage

```tsx
import { ModelFit, type FitModel } from "@/components/ui/model-fit";

const models: FitModel[] = [
  { id: "llama-8b", name: "Llama 3.1", params: 8, context: "128K", icon: <MetaLogo /> },
  { id: "qwen-14b", name: "Qwen 2.5", params: 14, context: "128K", icon: <QwenLogo /> },
  { id: "mistral-24b", name: "Mistral Small 3", params: 24, context: "32K", icon: <MistralLogo /> },
  { id: "llama-70b", name: "Llama 3.3", params: 70, context: "128K", icon: <MetaLogo /> },
];

export function WillItRun() {
  return <ModelFit models={models} machine={{ name: "MacBook Pro", detail: "M3 Max", total: 36, free: 28, icon: <AppleLogo /> }} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| models | `FitModel[]` |  | The models: id, name, params (in billions), and optionally context, icon and sizes per quantization in GB |
| machine | `{ name: string; detail?: string; total: number; free: number; icon?: ReactNode }` |  | The machine: its name and chip (shown together as the title), total memory and what is free for models, in GB |
| quants | `FitQuant[]` | `Q4, Q5, Q8, F16` | The quantizations to switch between – id, label and bits per weight |
| quant | `string` |  | The quantization shown – leave it out and the component keeps it |
| onQuantChange | `(quant: string) => void` |  | Called when someone picks another quantization |
| title | `string` | `"Model fit"` | Read to screen readers as the section's name |
| className | `string` |  | Extra class on the outer element |

### Keyboard

- Tab: Moves to the quantization switch
- ← / →: Picks the previous or next quantization (mirrored in right-to-left pages)
- Home / End: Picks the first or last quantization

### Accessibility

- The quantization switch is a radiogroup with one tab stop; the picked option is aria-checked
- Every model reads its size, the memory it needs, what is free and whether it fits – the bars and meters are hidden from screen readers
- Fit is never told by color alone: the meter, the numbers and the summary carry it too

### Motion

- On load the head, the six models and the summary fade up one after another, the bars grow from the left and the numbers count up
- Switching the quantization grows or shrinks every bar to its new size, fills or empties the meters and counts the numbers along
- With reduced motion everything shows at once and changes without animation

### Responsive

- Two columns from about 420px wide, one below
- Under 340px the quantization switch moves below the machine and spans the full width
- Long model and machine names end in an ellipsis; the full name is in the tooltip

### Notes for AI

- Fit: under half of the free memory runs fast (green), under 80% runs well (blue), up to all of it is tight (amber), more won't fit (red)
- Pass free as what is left for models (unified memory minus the system, or VRAM), not the total
- The dashed mark in every bar is the free memory, at the same place for every quantization – only the bars move
- Without sizes the memory is estimated as params × bits / 8 + 0.6 GB; pass real file sizes when you have them

### Requirements

- React 19

Related: model-picker, model-router, model-usage, context-window
