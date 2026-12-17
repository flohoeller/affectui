# Mail Compose, clean style (Pro)

An email an agent writes for you while you watch – {variables} as softly tinted pills, links with their logo and recipients picked from your contacts, ready to edit and send

- Page: https://www.affectui.com/components/mail-compose
- Section: Components · Agents
- Install: `npx shadcn@latest add https://www.affectui.com/r/mail-compose-clean.json` (needs the Pro access key)
- Import: `@/components/ui/mail-compose-clean`

### When to use

- An agent drafts an email – outreach, a follow-up, a reply – and people should watch it write and then make it their own
- Templates with placeholders ({first name}, {company}) that get filled in later, shown as pills instead of raw braces
- A compose window inside a mail or CRM screen, where the agent and the model sit right next to Send

### When not to use

- A finished email to read, approve or reject – use Email Draft
- A chat message to an assistant – use Chat Composer
- Rewriting or polishing a text someone already wrote – use Writing Assistant

### Usage

```tsx
import { MailCompose, type MailSegment } from "@/components/ui/mail-compose-clean";

const lines: MailSegment[][] = [
  ["Dear ", { variable: "prospect first name", tone: "purple" }, ","],
  [],
  ["Worth a quick chat? Pick a time here ", { chip: "Lena – Call Intro", href: "https://cal.com/lena" }],
  [],
  ["Best regards,"],
  ["Lena"],
];

export function Outreach({ draft }: { draft: { writing: boolean } }) {
  return (
    <MailCompose
      from={{ id: "lena", name: "Lena Hoffmann", email: "lena@relaylabs.io", avatar: "/lena.jpg" }}
      to={[{ id: "noah", name: "Noah Bennett", email: "noah@northwind.io" }]}
      contacts={contacts}
      subject="Quick intro – 15 minutes next week?"
      lines={lines}
      writing={draft.writing}
      agent={{ id: "outreach-writer", name: "Outreach writer" }}
      model={{ name: "Opus 5.5", logo: <ClaudeLogo /> }}
      onDraft={() => regenerate()}
      onSend={(mail) => sendEmail(mail)}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| lines | `MailSegment[][]` |  | The message, one array per line – each piece is text, { variable, tone? } or { chip, icon?, href? }; [] is an empty line |
| subject | `string` |  | The subject – the agent writes it first |
| from / to | `MailPerson / MailPerson[]` |  | { id, name, avatar?, email? } – the sender and the people it goes to at first; click one for their email |
| contacts | `MailPerson[]` |  | People to pick from when you click Add – listed below the email field |
| writing | `boolean` |  | While true the agent writes the subject and the lines in; turning it on again starts over |
| speed | `number` |  | Milliseconds per letter – 26 by default |
| onWritten | `() => void` |  | Every line is written |
| agent | `{ id, name, color? }` |  | The agent that writes – its pixel mark comes from the id, blue by default |
| activity | `string` |  | What the agent does while it writes – "Writing…" by default |
| model / models | `MailModel / MailModel[]` |  | { name, logo? } – the model it writes with, and the ones to pick from |
| onModelChange | `(model) => void` |  | Another model was picked |
| onDraft | `() => void` |  | Draft with AI was clicked – usually sets writing again |
| onPrompt | `(prompt: string) => void` |  | Draft with AI asks first: a field opens above the buttons, Enter hands you what was typed – set the lines and writing from it. Takes the place of onDraft |
| promptPlaceholder | `string` | `"What should it say?"` | The prompt field's placeholder |
| onChange | `({ subject, text }) => void` |  | Every edit of the subject or the text; pills come back as {name} |
| onRecipientsChange | `(to) => void` |  | Someone was added or removed |
| onAttach | `(files: File[]) => void` |  | Files picked with the paperclip |
| onSend | `(mail) => void` |  | { subject, text, to, model, files } – Send was clicked |
| onDiscard | `() => void` |  | Discard was clicked – the subject, the text and the files are emptied |
| className | `string` |  | An extra class on the root |

### Accessibility

- The card is a section named "Compose email"; the message is a multi-line textbox once the agent is done, marked aria-busy while it writes
- The agent's activity is a status, so screen readers hear what it does; Send stays disabled while it writes
- People are buttons that open their card; the × to remove one shows on hover and on keyboard focus
- Add opens a dialog with a combobox: arrows move through the people, Enter adds a typed email (or several, split by commas) and closes, Escape closes and focus goes back to Add
- The model menu is a menu of radio items with arrow keys and Escape; a focus ring shows only for the keyboard
- ⌘Enter (Ctrl+Enter) sends from anywhere in the card; with onPrompt, Draft with AI opens a field where Enter writes and Escape closes

### Motion

- The agent writes the subject and then the text behind a caret, a beat longer after a pill and at the end of a line
- Pills and link chips fade in softly as they are reached, without any bounce
- The pixel mark twinkles and the activity shimmers while it writes; writing again fades the old text first
- Reduced motion turns all of it off – the whole draft is there at once

### Responsive

- Every line has a fixed height, so nothing moves while the agent writes
- The To line stays one line: whoever doesn't fit goes into a "+4" chip with their faces, which lists them on click
- The Add window opens right under Add, inside the card, with a soft shadow
- Discard hides below 420px; below 340px Send keeps only its icon
- Light and dark: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Send one array per line and keep variables as { variable } pieces, never as raw {braces} in text
- Write the subject first and short; the agent's activity should say what it is doing ("Writing the intro…")
- Don't send anything yourself – onSend is the person's click

### Requirements

- React 19

Related: email-draft, writing-assistant, chat-composer, model-picker
