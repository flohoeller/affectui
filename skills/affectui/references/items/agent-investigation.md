# Agent / Investigation (Pro)

A team of agents looking into an incident – the run as branches that fork and join, every step to open, and what they found with the fix to approve

- Page: https://www.affectui.com/screens/agent-investigation
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/agent-investigation.json` (needs the Pro access key)
- Import: `@/components/ui/agent-investigation`

### When to use

- Showing how a team of agents worked through one task – who did what, in parallel, and where they joined
- Reviewing what the agents found and approving or denying the change they propose

### When not to use

- A single agent's run on one time axis – use Agent / Run Detail
- Many runs at once – use Agent / Executions

### Usage

```tsx
import { AgentInvestigationScreen } from "@/components/ui/agent-investigation";

export default function Page() {
  return (
    <AgentInvestigationScreen
      title="Latency spike"
      agents={agents} // [{ id, name, parent?, start?, tone? }]
      steps={steps} // [{ id, agent, label, start, end, tokens?, failed?, input?, output?, code?, error?, detail?, cost? }]
      result={{ finding, fix }}
      usage={{ model: "Claude Opus 5.5", provider: "Anthropic", logo: <ClaudeLogo />, firstToken: 420, speed: 86, input: 46840, cached: 30200, output: 9200, cost: 0.087 }}
      onApprove={(result) => api.applyFix(result)}
      onDeny={(result) => api.dismiss(result)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| title | `string` | `"Latency spike"` | What the run looked into – the page's title |
| runId | `string` |  | The run's id in the line under the title |
| startedAt | `string` |  | When it started, in words – "Today, 14:02" |
| agents | `AivAgent[]` |  | The lead and its sub-agents – who branches off whom, when, and in which colour |
| steps | `AivStep[]` |  | Every step – its agent, label, start and end in seconds, tokens, whether it failed, and what went in and out, a query or change as code, why it failed, a short fact and its cost |
| result | `{ finding, fix? }` |  | What the agents found, and the change they propose |
| usage | `AivUsage` |  | The model with its provider and logo, time to first token, speed, input, cached and output tokens and the cost – every agent's share comes from its steps' tokens |
| onApprove | `(result) => void` |  | Approve the fix |
| onDeny | `(result) => void` |  | Deny the fix |
| onShare | `() => void` |  | Share in the bar |
| loading | `boolean` |  | Gray branches, steps and result |
| empty | `boolean` |  | The run hasn't started |

### Keyboard

- ↑ / ↓: From step to step – the list is one stop in the tab order
- Home / End: To the first or last step
- Enter: Open the step on the right – again on the open step folds it away

### Accessibility

- Each step reads its label, agent, time and whether it failed, and says whether it is open
- The token split is named with every part; a failed step says why in words, not only in red
- Rings show for the keyboard only

### Motion

- The run plays as branches again and again; Replay starts it over
- The steps follow the branches: a running step twinkles with a Running badge, the ones still ahead wait pale
- All motion stops under reduced motion

### Responsive

- A step opens in the App Shell's work area – resizable, and it folds away; it shows where the step sat in the run and its share of time, tokens and cost
- A long run scrolls inside the steps card, so Usage beside it keeps its height
- The result runs across the bottom; narrower screens put usage under the steps; on phones the steps drop the agent's name and the numbers go two by two
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell, Agent Branches and Button (installed with it)

Related: agent-run-detail, agent-orchestration, agent-handoffs, agent-releases
