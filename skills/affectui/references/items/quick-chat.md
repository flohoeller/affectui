# Quick Chat (Pro)

A single chat field that opens into a small card when you send – with a message whose words you can still swap, the agent's answer and its files in a folder

- Page: https://www.affectui.com/components/quick-chat
- Section: Components · Chat
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/quick-chat.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/quick-chat-clean.json` (needs the Pro access key) – lands as `quick-chat-clean.tsx`, import from `@/components/ui/quick-chat-clean` – its docs: `quick-chat-clean.md`
- Import: `@/components/ui/quick-chat`

### When to use

- A small assistant inside another tool – a canvas, an editor, a dashboard – that should stay out of the way until it is used
- One request, one result: the answer matters more than the history
- Starting people off with a message that is ready to send

### When not to use

- A full conversation people scroll through – use Chat Composer with your own message list
- Long runs with many steps – use Agent Plan or Thinking State

### Usage

```tsx
import { useState } from "react";
import { QuickChat, type QuickChatTurn } from "@/components/ui/quick-chat";

export function Assistant() {
  const [turns, setTurns] = useState<QuickChatTurn[]>([]);

  const send = async (message: string) => {
    const id = crypto.randomUUID();
    const startedAt = Date.now();
    const update = (change: Partial<QuickChatTurn>) =>
      setTurns((list) => list.map((t) => (t.id === id ? { ...t, ...change } : t)));

    setTurns((list) => [...list, { id, message, status: "running", label: "Deck writer", startedAt }]);
    const answer = await agent.run(message, { onProgress: update }); // { steps } or { result }
    update({ status: "done", answer, duration: Date.now() - startedAt });
  };

  return (
    <QuickChat
      defaultValue="Turn Q4 report into a short deck"
      turns={turns}
      onSend={send}
      onNew={() => setTurns([])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| turns | `QuickChatTurn[]` |  | { id, message, status, label, startedAt?, duration?, steps?, answer?, result?, acted? }. The last turn shows; an empty list is the field alone |
| onSend | `(message: string) => void` |  | A message was sent: add a turn |
| onNew | `() => void` |  | New chat: stop the run and empty the list – the card closes and leaves an empty field |
| title | `string` | `the first message` | Name of the chat, shown while the card is folded up |
| defaultValue | `string` |  | The message waiting in the field |
| placeholder / followUpPlaceholder | `string` | `"Ask anything…" / "Ask follow-up…"` | Text in the empty field, before and after the card opened |
| mentions | `{ name, icon }[]` |  | Names that show as a small chip with their logo in the bubble |
| tweaks | `QuickChatOption[][]` |  | Words that can be swapped in the bubble. Each group is one menu of { value, label?, icon? } |
| onTweak | `(id: string, message: string) => void` |  | A word was swapped – gets the whole new message |
| action / onAction | `{ label, doneLabel } / (id: string) => void` |  | The action in the last row. Set acted on the turn once it is taken |
| onOpenResult | `(id: string) => void` |  | Click on the folder |
| models / model / onModelChange | `QuickChatOption[] / string / (model: string) => void` |  | The model menu in the last row |
| agent | `string` | `"agent"` | The agent's id – its pixel mark is drawn from it |
| className | `string` |  | Extra class on the root |

### Keyboard

- ↵: Sends the message
- Shift / ↵: New line
- ↑ / ↓: Move in a menu, or open it from its button
- Esc: Closes the menu

### Accessibility

- The start of a run and the finished answer are announced in a polite live region
- Menus are role="menu" with menuitemradio entries and give the focus back when they close
- While closed or folded, the layer is inert – nothing in it can be reached
- Folding moves the focus to the title, opening moves it back to the fold button; both carry aria-expanded

### Motion

- The layer opens to its full height once (560 ms); steps, files and answer then appear in the room that is already there
- The message flies from the field into its bubble, the agent's mark from the field to its answer
- Folded up, the title takes the place of the field; the mark keeps twinkling while the agent works
- Every new file drops into the folder; on hover the folder opens a little
- With prefers-reduced-motion everything switches instantly

### Responsive

- Fills its container up to 320px
- Touch screens get larger buttons on the same grid
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- The component runs nothing itself: it shows turns as passed and reports onSend, onNew, onTweak and onAction
- On onTweak keep the turn's id and set it back to running with the new message
- Raise result.items as files arrive – each one drops into the folder

### Requirements

- React 19

Related: chat-composer, thinking-state, ai-answer, model-picker
