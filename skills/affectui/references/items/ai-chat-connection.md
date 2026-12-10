# AI Chat / Fix Connection (Pro)

A chat that repairs a broken connection – it tests it step by step beside the chat, explains what's wrong and fixes it, but saves nothing until every check passes

- Page: https://www.affectui.com/screens/ai-chat-connection
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/ai-chat-connection.json` (needs the Pro access key)
- Import: `@/components/ui/ai-chat-connection`

### When to use

- A connection broke – an API key, an OAuth app, a webhook – and runs that use it fail: the assistant finds out why instead of showing a red error and a form
- Repairs that touch settings: every check shows beside the chat, the fix changes the field in place with the old value struck through, and nothing is saved until all checks pass and you say so

### When not to use

- Adding a new connection from a catalog – use Integrations
- Building the workflow that uses it – use AI Chat / Workflow Builder

### Usage

```tsx
import { AiChatConnectionScreen } from "@/components/ui/ai-chat-connection";

export default function Page() {
  return (
    <AiChatConnectionScreen
      onTest={() => connections.test("openai")}
      onApply={(field, value) => draft.set(field, value)}
      onSave={() => connections.save(draft)}
      onPrompt={(text) => assistant.send(text)}
      onNavigate={(label) => router.push(routes[label])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| prompt | `string` | `"Write post fails with a 401…"` | The message the screen opens with – the sample plays it |
| onPrompt | `(prompt: string) => void` |  | Called when a message is sent |
| onTest | `() => void` |  | Called when the checks run – from the assistant or from Test connection; run your checks and feed their results into your copy of the screen |
| onApply | `(field: string, value: string) => void` |  | Called when the assistant's fix is taken – the field and its new value, not saved yet |
| onSave | `() => void` |  | Called when the connection is saved – only offered once every check passes |
| chats | `ShellChat[]` |  | The chats in the sidebar |
| loading | `boolean` |  | Gray lines in the chat and the connection |
| empty | `boolean` |  | Nothing asked yet – the assistant offers to test the connection |
| workspace | `string` | `"Northwind"` | The workspace in the sidebar |
| onNavigate | `(label: string) => void` |  | Called with the label of a sidebar item |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: Through the chat's questions and suggestions, the composer, then Test connection
- ← / →: On the chat's edge: make the chat wider or narrower (Shift for bigger steps)
- Home / End: On the chat's edge: narrowest or widest

### Accessibility

- The thread is a live region – the assistant's findings and questions are read out
- Each check is named with its state and what it found; a changed field reads out as Before and Now
- Names and messages take their direction from their text (dir="auto"); a finding cut short shows in full on hover
- Rings show for the keyboard only – never on the composer

### Motion

- The checks run one after another – the one at work shows a spinner and its line shimmers like Agent Crew's task line, then its badge pops in green, amber or gray
- A fixed field glows once in blue; the assistant's words arrive a few at a time and its pixel mark twinkles while it works
- With prefers-reduced-motion nothing shimmers, pops or twinkles – results show at once

### Responsive

- The sidebar starts folded; the chat keeps 380px (330 on narrower screens), the connection the rest
- Drag the chat's edge like the sidebar's: 300–560px, the connection keeps 420px; a double click goes back to the default
- On phones Chat and Connection switch at the top – Chat gets an amber dot when a question waits; a field's name sits above its value
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell, Assistant Home and Chat Composer (installed with it)

Related: ai-chat-workflow, integrations, agent-step-inspector, ai-chat-agents
