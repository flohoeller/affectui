# Self-Review Loop (Pro)

An agent that critiques and rewrites its own work until it passes – every round a turn of a spiral winding in, the score rising in the middle

- Page: https://www.affectui.com/components/self-review-loop
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/self-review-loop.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/self-review-loop-clean.json` (needs the Pro access key) – lands as `self-review-loop-clean.tsx`, import from `@/components/ui/self-review-loop-clean` – its docs: `self-review-loop-clean.md`
- Import: `@/components/ui/self-review-loop`

### When to use

- An agent that checks its own work before you see it: a writer drafts, a critic scores and says what is wrong, the writer tries again
- Showing how good a result got and why – every round with the critic's verdict, the score it gave and how much it rose
- Loops with a limit: the rounds still allowed wait as loading rows, and the loop says when it passed or when it stopped

### When not to use

- Several attempts racing at once and the best one picked – use Parallel Attempts
- A judge comparing answers two at a time – use Judge Bracket
- A whole team's steps and every time the run went back – use Agent Loop

### Usage

```tsx
import { SelfReviewLoop, type ReviewRound } from "@/components/ui/self-review-loop";

const rounds: ReviewRound[] = [
  { id: "r1", draft: "wrote the first draft, 182 words", critique: "Too long, no price in the subject", score: 58 },
  { id: "r2", draft: "cut it to 96 words, price in the subject", critique: "Tone too formal for our list", score: 74 },
  // The round running now – "writing" while the writer works, "reviewing" while the critic reads
  { id: "r3", draft: "rewrote the opening in our voice", phase: "reviewing" },
];

export function Review() {
  return (
    <SelfReviewLoop
      rounds={rounds}
      writer={{ id: "writer", name: "Writer" }}
      critic={{ id: "critic", name: "Critic", color: "#8b5cf6" }}
      threshold={85}
      maxRounds={5}
      task="Launch email for Pricing v2"
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| rounds | `ReviewRound[]` |  | { id, draft, critique?, score?, phase? } oldest first – pass them again whenever a round starts, moves on or gets its score |
| phase | `"writing" \| "reviewing" \| "done"` | `"done"` | Per round – writing while the writer works, reviewing while the critic reads; done shows the critique and score |
| score | `number` |  | Per round – the critic's score, 0–100; at or above the threshold the round passes |
| critique | `string` |  | Per round – what the critic found, the round's one line once it is done |
| draft | `string` |  | Per round – what the writer did; shown on hover and read to screen readers |
| writer | `ReviewAgent` | `{ id: "writer", name: "Writer" }` | { id, name, color? } – who writes; blue unless you give a color |
| critic | `ReviewAgent` | `{ id: "critic", name: "Critic" }` | { id, name, color? } – who reviews; purple unless you give a color |
| threshold | `number` | `85` | The score a round needs to pass |
| maxRounds | `number` | `5` | How many rounds the loop may take – one turn of the spiral each, 1 to 12 |
| task | `string` |  | What the loop works on, next to the title |
| title | `string` | `"Self-review"` | Shown on top |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Nothing to focus – the loop is read, not operated; put actions like Approve next to it

### Accessibility

- A labelled region; the rounds are an ordered list, each read as its round, what the writer did, the critic's verdict and the score out of 100
- Where the loop stands – "Round 2 · Reviewing", "Passed in 3 rounds" – is announced politely when it changes
- The spiral, the rings and the loading rows are decoration and hidden from screen readers
- Passing is never color alone: the status says it in words and the score says "passed"

### Motion

- The half of the spiral running now carries a soft spark round and round in its agent's color; a finished half draws itself in with a spark at its tip and its dot lands at the end
- The score in the middle counts up to the new one; when a round passes, a green line runs from the spiral into the middle
- Each round's ring fills up to its score, a short arc turns in it while the round runs
- Rounds still to come shimmer like loading rows; the agent at work twinkles
- With prefers-reduced-motion everything simply appears

### Responsive

- Every row has a fixed height and every round already has its place, so nothing jumps while the loop runs
- Narrower than 500px the spiral sits on top and the rounds go under it, and the task steps back
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Append rounds as they start – a new round with phase "writing", then "reviewing", then done with its critique and score
- Keep scores on 0–100 and set threshold to your critic's pass mark; the loop ends on the first round that reaches it
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon
- The writer's color is --ui-srl-writer, the critic's --ui-srl-critic; the gray layer behind the rounds is --ui-srl-layer

### Requirements

- React 19

Related: agent-loop, parallel-attempts, judge-bracket, decision-loop
