# Inference Trace (Pro)

One request to a local model as a waterfall – loading, prefill, decode and streaming on one time axis, with time to first token and tokens per second

- Page: https://www.affectui.com/components/inference-trace
- Section: Components · Data display
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/inference-trace.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/inference-trace-clean.json` (needs the Pro access key) – lands as `inference-trace-clean.tsx`, import from `@/components/ui/inference-trace-clean` – its docs: `inference-trace-clean.md`
- Import: `@/components/ui/inference-trace`

### When to use

- Showing where the time of one request to a local model went – loading, prefill, decode and streaming
- A local AI app, a model playground or a dev tool that runs open-weight models with Ollama, llama.cpp, MLX or LM Studio
- Comparing quantizations or machines by time to first token and tokens per second

### When not to use

- Many requests or a whole agent run with tool calls – use Trace Waterfall
- Checking which model fits the machine before it runs – use Model Fit
- Downloading a model – use Model Pull

### Usage

```tsx
import { InferenceTrace, type TraceStep } from "@/components/ui/inference-trace";

// Times in ms from the request – leave end out while a step runs
const steps: TraceStep[] = [
  { id: "load", label: "Load weights", detail: "4.9 GB", kind: "load", start: 0, end: 820 },
  { id: "tok", label: "Tokenize", detail: "1,240 tokens", kind: "tokenize", start: 820, end: 842 },
  { id: "pre", label: "Prefill", detail: "1,240 tokens", kind: "prefill", start: 842, end: 1190 },
  { id: "dec", label: "Decode", detail: "96 tokens", kind: "decode", start: 1190 },
];

export function Trace({ now }: { now: number }) {
  return (
    <InferenceTrace
      model={{ name: "Llama 3.1 8B", detail: "Q4_K_M · MacBook Pro M3 Max", icon: <MetaLogo /> }}
      steps={steps}
      now={now}
      span={6000}
      firstToken={1190}
      tokens={96}
      speed={42.3}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| model | `{ name: string; detail?: string; icon?: ReactNode }` |  | The model: its name, a detail line (quantization, machine) and the maker's logo |
| steps | `TraceStep[]` |  | The steps: id, label, start and end in ms, and optionally detail and kind (load, tokenize, prefill, cache, decode, stream, other) |
| now | `number` |  | Ms since the request started – running steps reach up to it, the badge counts with it |
| span | `number` |  | Length of the time axis in ms – keeps the scale still while the request runs |
| firstToken | `number` |  | When the first token came, in ms – draws the dashed line and the first value below |
| tokens | `number` |  | Tokens generated so far |
| speed | `number` |  | Tokens per second |
| title | `string` | `"Inference trace"` | Read to screen readers as the section's name |
| className | `string` |  | Extra class on the outer element |

### Accessibility

- The badge is a polite live region, so screen readers hear Generating and Done – not every millisecond
- Every step reads its name, its detail and how long it took or that it is still running; the bars and gridlines are hidden from screen readers
- The first token, speed and tokens are plain text below the chart
- Nothing is told by color alone: the names, durations and the badge carry it too

### Motion

- On load the rows fade up one after another and the bars grow in from the start of the axis
- A running bar grows live, a sheen runs along it and its leading edge blinks softly
- The check in the Done badge pops in once
- With reduced motion the fades, grows, sheens and blinks are off and the spinner turns slowly

### Responsive

- Under 520px wide the label column narrows and the details are left out
- Under 420px the bar moves below the step's name and spans the full width, with the details back
- On phones the badge moves to a line of its own when a long model name needs the room
- Long model and step names end in an ellipsis

### Notes for AI

- All times are in ms from the start of the request; the component formats them as ms, s or minutes, and the axis picks round steps (2 s, 15 min)
- Leave end out for running steps and pass now – they reach up to it; steps that start after now wait in a faint row and don't stretch the axis
- Load is amber, prefill blue, the KV cache light blue, decode green in thin slices, stream light green, everything else gray
- Duplicate step ids are shown once; negative or missing start times count as 0, and an end before its start as a step of 0 ms

### Requirements

- React 19

Related: trace-waterfall, model-fit, model-pull, agent-sequence
