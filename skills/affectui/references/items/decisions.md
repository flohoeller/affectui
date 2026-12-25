# Agent / Decisions (Pro)

A full-page inbox for what your agents need decided – each item opens at full size, an email, a code change, screenshots or a contract, with the answer always in one place

- Page: https://www.affectui.com/screens/decisions
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/decisions.json` (needs the Pro access key)
- Import: `@/components/ui/decisions`

### When to use

- Your agents hand you finished work to decide on, and you have to see it to decide: an email before it goes out, a code change, screenshots, a contract
- Decisions of different kinds land in one place, and the answer should always sit in the same spot

### When not to use

- Short questions with options and trade-offs from one orchestrator – use Agent / Inbox
- A few quick yes-or-no decisions inside another page – use Decision Inbox or Approval Card

### Usage

```tsx
import { DecisionsScreen, type DecisionItem } from "@/components/ui/decisions";

const initial: DecisionItem[] = [
  {
    id: "outage-reply",
    question: "Send this reply to Dana about the outage?",
    context: "She asked for a refund. One month of credit is inside the policy.",
    agent: { id: "support", name: "Support agent", color: "#0190fe" },
    at: Date.now() - 4 * 60_000,
    content: [
      {
        type: "email",
        to: { name: "Dana Whitfield", email: "dana@northwind.co" },
        subject: "Re: Two hours without exports",
        body: "Hi Dana, …",
      },
    ],
    primary: { label: "Send email", done: "Email sent" },
    secondary: { label: "Don't send", done: "Not sent" },
  },
];

export default function Page() {
  const [items] = useState(initial);
  return (
    <DecisionsScreen
      items={items}
      onDecide={(item, answer) => api.answer(item.id, answer)}
      onUndo={(item) => api.reopen(item.id)}
      onNavigate={(label) => router.push(routes[label])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| items | `DecisionItem[]` | `sample items` | What waits on you, in the order it should show: { id, question, context?, agent: { id, name, color? }, at, content, primary, secondary }. at is a timestamp in ms; primary and secondary are { label, done } – the button and what it says once it's answered. Pass a stable array (state) – the screen follows it when it changes, and answers stay with their id |
| items[].content | `DecisionContent[]` |  | What the decision is about – several show as tabs, label names the tab. email { to, subject, body, replyTo? } · code { files: { path, diff }[] } with a unified diff · images { images, mode?: "single" | "compare" | "pick", recommended?, ratio? }, each image { id, label, src? or node?, note? } · document { title, meta?, sections: { heading?, text: (string | { id, remove?, insert? })[] }[] } · custom { node, icon? } |
| defaultSelected | `string` | `the first item` | The item open when the screen starts, by id |
| onDecide | `(item: DecisionItem, answer: DecisionAnswer) => void` |  | Called the moment you answer, with { verdict: "primary" | "secondary" | "changes", note?, image?, email?, rejected? } – your own words, the picked image, the email as you edited it and the changes you turned down. The screen itself sends nothing |
| onUndo | `(item: DecisionItem) => void` |  | Called when an answer is taken back. If yours can't be reversed once it's out, hold it back for a few seconds |
| onNavigate | `(label: string) => void` |  | Called with the label of a sidebar item |
| workspace | `string` | `"affectui"` | The workspace in the sidebar |
| user | `{ name: string; avatar?: string }` | `{ name: "Alex Morgan" }` | Account at the bottom of the sidebar |
| loading | `boolean` |  | While your items load: gray rows and a gray item in the shape of the real ones |
| empty | `boolean` |  | Nothing asked yet: the list says so and the item's place explains what will land there |
| className | `string` |  | Extra class on the root |

### Keyboard

- J / K: Next and previous item, as long as you're not typing
- ↑ / ↓ / Home / End: In the list, one stop for Tab: walk the rows. Next to the item they open it, on phones they only move
- Enter: On a row: go into its item
- A: The main answer
- D: The other answer – or Ask for changes, once you wrote something
- R: Write your own words
- Enter: In your own words: ask for changes. Shift Enter starts a new line. On touch devices Return is the new line and the button sends
- 1 / – / 9: Pick that image; with the focus on the images the arrow keys move between them
- Z: Take the last answer back
- /: Search; ↓ goes from there into the results
- ← / →: On the tabs: switch between them; on two compared screenshots: move the line
- Enter / Space: On a change in a document: take it or keep the old words
- Esc: One step back: out of a text field to its question, from the item to its row in the list

### Accessibility

- The list is a labelled navigation, the open row is marked with aria-current; the item is a region named by its question
- After an answer the focus moves to the next question's heading, after Undo to the one that came back, and to the closing note once nothing is left – it's never dropped
- A polite live region says what happened: "Email sent. 4 left.", "Taken back: …"
- Images to pick are a radio group, the compare line is a range slider, a document's changes are toggle buttons with ins and del inside
- The two answers and Undo name their key in the tooltip and in aria-keyshortcuts; shortcuts never fire while you type or a menu is open, and a held key answers one item only
- Every control shows the accent focus ring for the keyboard only; text fields firm up their edge instead

### Motion

- One moment: the button turns into a check with what happened, the row folds out and lands under Decided while the next item glides in
- The buttons keep their width while their words change, so nothing around them moves
- With prefers-reduced-motion nothing slides, folds or draws

### Responsive

- Fills its container – give it the full viewport height in your app (100dvh, so phone browser bars don't cover the answer)
- The list is 320px wide, the item grows up to 900px; its content fades out just above the answer
- Below 680px the list fills the screen; a row opens its item full-width with a way back
- Your own words grow to eight lines, then scroll inside the field; the buttons stay where they are
- On touch devices controls take taps on 44px of height, text fields are 16px so iOS doesn't zoom, and hover looks don't stick
- While you write on a phone, the screen ends above the on-screen keyboard, so both answers stay in reach; the safe area at the bottom is kept free
- The filter is never taller than the window and scrolls inside
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"; right-to-left layouts mirror, code and compared pictures stay left to right

### Notes for AI

- Items need a stable, unique id; repeated ids are dropped
- Write question as a real question the two buttons answer, and context as the agent's reason in one or two sentences
- Name the buttons after what happens (Send email, Merge), not Yes and No; done is the same thing in the past
- Answers are kept in the screen while it lives – save them in onDecide and leave answered items out the next time you load

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell and Filter Menu (installed with it)

Related: inbox, decision-inbox, approval-card
