# Prompt History (Pro)

A chat's prompts on a rail like git – edit any of them and a new version branches out right there, while the one you left fades back but stays

- Page: https://www.affectui.com/components/prompt-history
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/prompt-history.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/prompt-history-clean.json` (needs the Pro access key) – lands as `prompt-history-clean.tsx`, import from `@/components/ui/prompt-history-clean` – its docs: `prompt-history-clean.md`
- Import: `@/components/ui/prompt-history`

### When to use

- Chats where people rework their prompts – edit one and the agent answers again from there, without losing the old answer
- Showing every version of a conversation at once: the way to the answer you're on in blue, the versions you left faded beside it
- Agents that write or change files – each answer carries a tag with the files it touched and what it cost

### When not to use

- An agent's own run, step by step – use Agent Checkpoints
- Saved prompts to reuse – use Prompt Library
- The conversation itself, message by message – use a chat thread

### Usage

```tsx
import { PromptHistory, type PromptTurn } from "@/components/ui/prompt-history";

const turns: PromptTurn[] = [
  { id: "t1", prompt: "Draft a launch email for our new pricing", files: ["Pricing launch/", "launch-email.docx", "pricing.xlsx"], cost: 0.04 },
  { id: "t2", parent: "t1", prompt: "Make it shorter", files: ["launch-email.docx"], cost: 0.02 },
  // A second turn after t1 is an edit of t2 – a new version branches out
  { id: "t3", parent: "t1", prompt: "Make it more playful", files: ["launch-email.docx"], status: "writing" },
];

export function History() {
  return (
    <PromptHistory
      turns={turns}
      head="t3"
      chat="Launch email"
      agent={{ id: "writer", name: "Writer" }}
      onEdit={(turn, prompt) => chat.resend(turn.parent, prompt)}
      onOpen={(turn) => chat.open(turn.id)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| turns | `PromptTurn[]` |  | { id, prompt, parent?, status?, files?, cost? } in the order they were asked – pass them again whenever one is added or changes |
| parent | `string` |  | Per turn, the one it follows – a turn whose parent already has a later one is an edit and starts a new version on its own lane |
| status | `"writing" \| "done" \| "failed" \| "stopped"` | `"done"` | Per turn – writing shimmers and its mark twinkles, failed gets a badge, stopped means you moved on while the agent answered |
| files | `string[]` |  | Per turn, the files its answer wrote or changed – a name ending in "/" is a folder; the first one names the tag, the rest count as +N |
| head | `string` | `the last turn` | Id of the turn you're on – the way to it is blue, every version off it fades back |
| onEdit | `(turn: PromptTurn, prompt: string) => void` |  | A prompt was edited – add a new turn with the same parent and the new text. Without it, the prompts have no Edit |
| onOpen | `(turn: PromptTurn) => void` |  | A version left behind was opened – move head to its last turn. Without it, those prompts have no Open |
| draft | `{ id: string; text: string } \| null` |  | Shows the edit box on a turn with this text, without taking focus – to play an edit back, e.g. in a demo |
| agent | `{ id: string; name: string }` | `{ id: "assistant", name: "Assistant" }` | The agent that answers – every answer gets its own pixel mark from its id and the turn's |
| chat | `string` |  | What the chat is about, next to the title |
| fileIcon | `(name: string) => ReactNode` |  | A logo of your own for a file – return nothing to keep the built-in one |
| formatCost | `(amount: number) => string` | `dollars, e.g. "$0.04"` | Formats each turn's cost and the total in the bar on top |
| title | `string` | `"Prompt history"` | Heading of the bar |
| className | `string` |  | Extra class on the root |

### Keyboard

- ↑ / ↓: Moves between the prompts
- Home / End: Jumps to the first or the last prompt
- Enter / Space: Edits the focused prompt in place – or opens a version you left
- Enter: In the edit box: sends the prompt as a new version
- Esc: Closes the edit box and returns to the prompt

### Accessibility

- The prompts are an ordered list with one tab stop; the arrow keys move between them
- Every prompt is a button that says its text, its version, its status, its files and whether it's a version you left
- The edit box is labelled and Send is disabled until the text changes; Esc returns focus to the prompt, and after sending it moves to the new version
- The count in the bar on top is announced politely when it changes
- Status is never color alone: failed has a badge, stopped says so, versions carry v2, v3

### Motion

- A new prompt rises in, its dot pops and the line to it draws itself down – the card grows smoothly to make room
- An edit bends a new lane out next to the prompt you changed; the version you left turns gray and fades back
- While the agent answers, the prompt shimmers, its pixel mark twinkles in a diagonal wave and a light sweep runs over the file tag
- Pointing at a prompt lifts it onto a soft gray fill and slides a pencil in beside it
- With prefers-reduced-motion everything simply appears

### Responsive

- Every row has a fixed height, so nothing jumps when an answer finishes or fails
- Past fourteen prompts the list scrolls inside the card and keeps the one you're on in view
- Long prompts end in an ellipsis and say themselves in full on hover; long file names shorten before their extension, so .docx stays in view; an empty prompt says so
- Narrow, the chat name, the file names, each turn's cost and the version count give way – the prompt keeps room, the logos, +N and the total stay
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Never remove turns after an edit – add the new one with the edited turn's parent; the old version stays and fades back by itself
- Mark what the agent was answering when the prompt is edited as "stopped"
- Lanes come from parent links alone: the first child keeps its parent's lane, every later child is a new version
- File logos come from the extension: folder (ends in /), doc/docx, xls/xlsx/csv, ppt/pptx, pdf, fig; images and the rest get a plain page
- The rail's blue is --ui-prh-link; how far a version left behind fades is --ui-prh-dim

### Requirements

- React 19

Related: agent-checkpoints, prompt-library, chat-composer, agent-tree
