# Feedback Memory (Pro)

See how an agent turns your corrections into rules it keeps – every piece of feedback joins the rule it became, and new rules wait for you to keep or forget them

- Page: https://www.affectui.com/components/feedback-memory
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/feedback-memory.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/feedback-memory-clean.json` (needs the Pro access key) – lands as `feedback-memory-clean.tsx`, import from `@/components/ui/feedback-memory-clean` – its docs: `feedback-memory-clean.md`
- Import: `@/components/ui/feedback-memory`

### When to use

- An agent learns from the corrections people give it – in support replies, drafts or reviews – and you want to show what it took away
- Letting people check a rule before the agent keeps it: every new rule asks Keep or Forget
- Showing which feedback a rule came from and how often the agent has used it since, so people trust the memory

### When not to use

- Several agents voting on one answer – use Agent Consensus
- One agent changing its mind source by source – use Belief Trail
- An agent checking its own draft against a bar before it answers – use Self-Review Loop

### Usage

```tsx
import { FeedbackMemory, type MemoryFeedback, type MemoryRule } from "@/components/ui/feedback-memory";

const feedback: MemoryFeedback[] = [
  { id: "f1", text: "Use her name, not 'Dear customer'", author: "Maya Chen", source: { label: "Intercom", icon: <IntercomLogo /> }, at: "Mon", rule: "r1" },
  { id: "f2", text: "Way too long, nobody reads this", author: "Jonas Weber", source: { label: "#support", icon: <SlackLogo /> }, at: "2h", rule: "r2" },
  // Leave rule out while the agent is still learning from it
  { id: "f3", text: "Replies should fit on a phone screen", author: "Priya Raman", at: "now" },
];

const rules: MemoryRule[] = [
  { id: "r1", text: "Greet customers by first name", topic: "Tone", used: 41, state: "kept" },
  { id: "r2", text: "Keep replies under 120 words", topic: "Length", state: "new" },
];

export function Memory() {
  return (
    <FeedbackMemory
      feedback={feedback}
      rules={rules}
      agent={{ id: "support-writer", name: "Writer" }}
      onKeep={(id) => keepRule(id)}
      onForget={(id) => forgetRule(id)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| feedback | `MemoryFeedback[]` |  | { id, text, author?, source?: { label, icon? }, at?, rule? } – what people told the agent; rule is the id of the rule it became, left out while the agent is still learning from it; icon is the source's logo, about 14px |
| rules | `MemoryRule[]` |  | { id, text, topic?, color?, used?, state? } – what the agent learned; state "new" asks Keep or Forget, "kept" is part of its memory; used is how often it applied the rule since |
| onKeep | `(rule: string) => void` |  | Called when a new rule is kept – without it the component keeps the rule itself |
| onForget | `(rule: string) => void` |  | Called when a new rule is forgotten – without it the component lets the rule go itself |
| agent | `{ id: string; name: string; color?: string }` | `{ id: "writer", name: "Writer" }` | The agent that learns – its pixel mark and name sit above the rules |
| limit | `number` | `8` | How many of the newest corrections show – older ones are counted as "+32 earlier" above the list and still back their rules |
| title | `string` | `"Feedback memory"` | Read to screen readers – the component shows no title row, put it under your own heading |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves to Keep and Forget on a new rule
- Enter / Space: Keeps or forgets the rule

### Accessibility

- A labelled region with two lists: your feedback and what the agent learned
- Every piece of feedback is read with the rule it became, "still learning from it" or "not kept"
- Whether the agent is learning, how many rules it keeps and how many wait for review is announced politely when it changes
- Lines, dots, rings and strength bars are decoration and hidden from screen readers; every rule says how many corrections it came from

### Motion

- A new line draws in with a spark in its rule's color, the rule's dot pops, the card glows once and one more strength bar grows
- Feedback the agent still learns from shimmers and its dot sends out soft rings
- Cards, lines and the board glide together when something comes or goes; a forgotten rule fades where it stood while its lines pull back
- With prefers-reduced-motion everything simply appears

### Responsive

- Cards keep a fixed height, so nothing jumps; the shorter column is centered against the longer one, long names, sources, topics and times cut off with an ellipsis
- Narrower than 560px the rules move on top, the feedback below, without lines
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass all feedback and rules each time – the component animates only what is new
- A rule shows how many corrections point to it; up to five fill its strength bars
- Feedback whose rule is gone is struck through; duplicate ids keep their first entry
- Pass feedback oldest first: only the newest limit show, the rest still count for their rules; large use counts read 12K, 1.3M
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon; people with the full 9-square mark

### Requirements

- React 19

Related: agent-consensus, belief-trail, self-review-loop, agent-activity-log
