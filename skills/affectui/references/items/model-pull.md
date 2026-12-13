# Model Pull (Pro)

A local model downloading like ollama pull, only calmer – each layer fills its own bar with speed and time left, then the digests are checked and it loads until Ready

- Page: https://www.affectui.com/components/model-pull
- Section: Components · Data display
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/model-pull.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/model-pull-clean.json` (needs the Pro access key) – lands as `model-pull-clean.tsx`, import from `@/components/ui/model-pull-clean` – its docs: `model-pull-clean.md`
- Import: `@/components/ui/model-pull`

### When to use

- Downloading a local, open-weight model – like ollama pull or LM Studio – and showing every layer as it comes in
- The whole way from download to a model you can use: pull, check the digests, load into memory, ready
- A desktop app, an installer or a model library page that pulls models onto someone's machine

### When not to use

- Deciding which model fits the machine before downloading – use Model Fit
- Picking one model to chat with – use Model Picker
- A single file upload or download with one bar – a plain progress bar is enough

### Usage

```tsx
import { ModelPull, type PullLayer } from "@/components/ui/model-pull";

// Sizes in bytes – update done as the bytes come in
const layers: PullLayer[] = [
  { id: "w1", label: "Weights", part: "1 of 2", kind: "weights", digest: "sha256:60e05f21…", size: 2.4e9, done: 1.1e9 },
  { id: "w2", label: "Weights", part: "2 of 2", kind: "weights", digest: "sha256:a4b8c1d9…", size: 2.3e9, done: 0.8e9 },
  { id: "tok", label: "Tokenizer", kind: "tokenizer", size: 7e6, done: 7e6 },
  { id: "tpl", label: "Template", kind: "template", size: 1600, done: 1600 },
];

export function Pull() {
  return (
    <ModelPull
      model={{ name: "Qwen 2.5 Coder 7B", icon: <QwenLogo /> }}
      layers={layers}
      phase="pulling"
      speed={480e6}
      eta={8}
      onRun={() => openChat()}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| model | `{ name: string; detail?: string; icon?: ReactNode }` |  | The model: its name, an optional detail before the size (a tag or quantization) and the maker's logo |
| layers | `PullLayer[]` |  | The layers: id, label, size and done in bytes, and optionally part (a tag like "1 of 3"), kind, digest and status |
| phase | `"pulling" \| "verifying" \| "loading" \| "ready" \| "failed"` |  | Where the pull stands – sets the badge, the steps and what shows at the bottom right |
| speed | `number` |  | Download speed in bytes per second, shown while pulling |
| eta | `number` |  | Seconds left, shown while pulling |
| loaded | `number` |  | How much is loaded into memory, 0–1, while loading |
| error | `string` | `"Download stopped"` | What went wrong, shown when failed |
| onRun | `() => void` |  | Shows a Run button once the model is ready |
| onRetry | `() => void` |  | Shows a Retry button when the pull failed |
| title | `string` | `"Model pull"` | Read to screen readers as the section's name |
| className | `string` |  | Extra class on the outer element |

### Keyboard

- Tab: Moves to the Run or Retry button
- Enter / Space: Runs the model or retries the pull

### Accessibility

- The badge is a polite live region, so screen readers hear Pulling, Verifying, Loading and Ready as they change – not every percent
- Every layer reads its name, how far it is and whether it is checked; the bars and icons are hidden from screen readers
- The steps are a list with the current one marked aria-current="step"
- State is never told by color alone: the badge, the size text and the marks carry it too

### Motion

- On load the layers fade up one after another
- While a layer downloads its bar grows smoothly and a sheen runs along it; while its digest is checked a light passes over it
- Finished layers, the Ready badge and the Run button pop in softly
- With reduced motion the sheens, pops and fades are off and the spinners turn slowly

### Responsive

- Under 460px wide the bar moves below the layer's name
- Under 380px only the current step is named at the bottom
- Digests show next to the name from 600px wide; below that they are left out
- Long model and layer names end in an ellipsis; the full name is in the tooltip

### Notes for AI

- Sizes, done and speed are in bytes; the component formats them as KB, MB, GB and TB
- Leave status out while pulling – it follows from done: nothing yet is queued, part is pulling, all is done
- Weights are blue, everything else (tokenizer, template, license, config) green, a failed layer red
- Duplicate layer ids are shown once; done is clamped between 0 and size

### Requirements

- React 19

Related: model-fit, model-picker, model-usage, trace-waterfall
