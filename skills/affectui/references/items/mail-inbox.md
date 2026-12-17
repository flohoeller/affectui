# Mail / Inbox (Pro)

A mailbox a mail agent sorts for you – what needs you, what it already drafted a reply to and what is only an update, each in a group you can fold

- Page: https://www.affectui.com/screens/mail-inbox
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/mail-inbox.json` (needs the Pro access key)
- Import: `@/components/ui/mail-inbox`

### When to use

- A mailbox or support inbox an agent triages – what needs a person, what it already answered in a draft, what is only an update
- Lists that should read like mail: who wrote, the subject and the start of the message on one line, a label and when it came

### When not to use

- A chat with one person or agent – use Agent Chat
- One question at a time for you to answer – use Agent / Inbox

### Usage

```tsx
import { MailInboxScreen } from "@/components/ui/mail-inbox";

export default function Page() {
  return (
    <MailInboxScreen
      mail={mail}
      onSend={(mail, text) => sendReply(mail.id, text)}
      onNavigate={(label) => router.push(routes[label])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mail | `Mail[]` |  | The mail – from, email, subject, body, group (needs, drafted, updates), label (customer, billing, product, partner, team, security), minutes since it came, unread, attachment, and what the agent made of it: its draft, why it needs you or a summary; drafting while the agent still writes |
| onSend | `(mail: Mail, text: string) => void` |  | Called by Send (or ⌘↵) in the reply under an open mail, with the text – the agent's draft or your own |
| loading | `boolean` |  | Gray rows |
| empty | `boolean` |  | No mail – inbox zero |
| workspace | `string` | `"affectui"` | The workspace in the sidebar – its mark sits white on a black square |
| onNavigate | `(label: string) => void` |  | Called with the label of a sidebar item |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: To the mailbox and Filter (or Archive and Mark as read with mail picked), Select all, each group head, then the list – one stop for all rows
- ↑ / ↓: In the list: the mail above or below
- Home / End: In the list: the first or last mail in view
- Enter: On a mail: open it in a tab of its own in the work area
- Space: On a mail: pick it, or put it back
- Enter / Space: On a group head: fold it or open it
- ⌘ / Enter: In the reply: send it
- Enter: On an attachment: open it in a tab of its own
- ⌘ / Enter: In a new mail: send it
- Enter / Esc: In Draft with AI's field: write the mail from what you typed, or close it
- Shift / F10: On a mail: its menu – read or unread, star, label, move to a group, snooze, archive, delete

### Accessibility

- A real table with column headers; each group head is a button that says whether it is open
- Unread mail is set firmer and its blue dot is named Unread; an attachment is read out by its name
- Picked rows carry aria-selected, the count of picked mail is read out as it changes, and Select all shows a dash while only some are picked
- Mail opens in a tab of its own in the App Shell's work area; with every tab closed it shows an empty state
- Names and subjects take their direction from their text (dir="auto")
- Rings show for the keyboard only

### Motion

- The agent's mark twinkles and Drafting shimmers while it still writes a reply, then turns into Draft ready
- A reply the agent wrote lands in the box with a short blur-in
- A group's chevron turns as it folds; rows and buttons take a soft hover; with prefers-reduced-motion nothing moves

### Responsive

- A wide message column on big screens; on phones each mail stacks – who and when on top, the message under it – with no sideways scroll
- On phones the head moves clear of the sidebar icon and a new mail's Send keeps only its icon
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell and Filter Menu (installed with it)

Related: inbox, accounts-database, agent-inbox-board, agent-chat
