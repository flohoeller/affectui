# Belief Trail (Pro)

Watch an agent change its mind source by source – every source it reads pulls a trail toward yes or no, until it lands on a verdict with how sure it is

- Page: https://www.affectui.com/components/belief-trail
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/belief-trail.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/belief-trail-clean.json` (needs the Pro access key) – lands as `belief-trail-clean.tsx`, import from `@/components/ui/belief-trail-clean` – its docs: `belief-trail-clean.md`
- Import: `@/components/ui/belief-trail`

### When to use

- A research agent answers a yes-or-no question – does this rule apply, is this claim true, should we move the date – and you want to see how it got there
- Showing which sources moved the agent toward yes and which pulled it toward no, so people can check the ones that mattered
- Live research: sources appear as the agent reads them and the verdict lands with how sure it is

### When not to use

- A log of everything several agents did, not one belief – use Agent Activity Log
- Where each sentence of an answer came from – use Source Map
- Several agents voting on one answer – use Agent Consensus

### Usage

```tsx
import { BeliefTrail, type BeliefSource } from "@/components/ui/belief-trail";

// In the order the agent read them – belief is how sure it is afterwards that the answer is yes, 0–100
const sources: BeliefSource[] = [
  { id: "wiki", title: "AI Act overview", domain: "Notion", icon: <NotionLogo />, belief: 68, note: "Chatbots must tell people they talk to an AI" },
  { id: "thread", title: "#legal – are support bots minimal risk?", domain: "Slack", icon: <SlackLogo />, belief: 55 },
  // Leave belief out while the agent still reads it
  { id: "memo", title: "Law firm memo on customer-facing bots", domain: "Google Drive", icon: <DriveLogo /> },
];

export function Research() {
  return <BeliefTrail sources={sources} expected={6} question="Does the AI Act apply to our support chatbot?" />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| sources | `BeliefSource[]` |  | { id, title, domain?, icon?, href?, belief?, note? } – in reading order; belief 0–100 is how sure the agent is afterwards that the answer is yes, left out while it reads; icon is the source's logo, about 14px; href makes the chip a link; domain and note show on hover |
| expected | `number` |  | How many sources the agent plans to read – the ones still to come wait as loading rows, and the verdict row is reserved, so nothing jumps |
| prior | `number` | `50` | How sure the agent was before it read anything – where the trail starts |
| labels | `{ no: string; yes: string }` | `{ no: "No", yes: "Yes" }` | The two ends of the scale, also used in the verdict |
| agent | `{ id: string; name: string; color?: string }` | `{ id: "researcher", name: "Researcher" }` | The agent that researches – drawn with its pixel mark; the name is read to screen readers |
| question | `string` |  | What the agent answers, next to the title |
| title | `string` | `"Belief trail"` | Shown on top |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Moves to sources with an href; the trail itself is read, not operated

### Accessibility

- A labelled region; the sources are a list, each read with its title, where the belief stands after it and why it moved
- Where the research stands – "Reading 3/6", then the verdict like "Yes · 88%" – is announced politely when it changes
- The trail, dots, rungs and progress circle are decoration and hidden from screen readers
- Direction is never color alone: every row says how far it moved (+18, −13) and the verdict is written out

### Motion

- When a source is done, the next piece of the trail draws in with a spark at its tip, its dot lands and a dashed rung grows out across the scale
- The source being read gets a dashed lead that grows down to it, a pulsing dot, a light band sweeping over its row and a twinkling mark
- New rows fade up; at the end the trail runs down to the verdict, which lands as a badge
- With prefers-reduced-motion everything simply appears

### Responsive

- Rows keep a fixed height and the rows still to come are reserved, so nothing jumps while the agent reads
- Narrower than 480px the scale gets narrower and the question and how far each source moved step back
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Pass all sources each time – the ones already read plus the one being read without a belief; the component animates only what is new
- belief is how sure the agent is that the answer is yes after the source, not how much the source moved it – the component works out the shift
- Duplicate ids keep their first entry and a belief that is not a number keeps the one before; more than 40 sources all show, only the rows still to come are capped
- The percent in the verdict is how sure the agent is of the verdict: a belief of 9 reads "No · 91%"
- Blue means a source moved the agent toward yes, pink toward no, gray not at all – set --ui-btr-yes, --ui-btr-no and --ui-btr-flat to change them
- Agents are drawn with their pixel mark from their id, never a bot or sparkles icon

### Requirements

- React 19

Related: agent-activity-log, source-map, agent-consensus, self-review-loop
