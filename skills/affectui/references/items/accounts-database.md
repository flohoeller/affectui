# Accounts / Database (Pro)

The companies a research agent tracks, as an airy table – each with its mark, the signal the agent found, how its team grew and how well it fits you

- Page: https://www.affectui.com/screens/accounts-database
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/accounts-database.json` (needs the Pro access key)
- Import: `@/components/ui/accounts-database`

### When to use

- A database of companies, people or deals that an agent keeps filling – what it found, when, and what to look at first
- Tables that should read easily rather than pack in data: tall rows, a mark per entry, one coloured tag, a fit ring, a hairline between rows

### When not to use

- Dense data with many columns to compare – use Data Table
- A pipeline by stage – use CRM or Kanban

### Usage

```tsx
import { AccountsDatabaseScreen } from "@/components/ui/accounts-database";

export default function Page() {
  return (
    <AccountsDatabaseScreen
      accounts={accounts}
      onOpen={(account) => router.push(`/accounts/${account.id}`)}
      onNavigate={(label) => router.push(routes[label])}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| accounts | `Account[]` |  | The rows – name, country, logo, signal (hiring, funding, launch, market, growth, leadership), people, growth in percent, hours since found, fit score from 0 to 100; domain, industry, founded and stage fill the side panel |
| onOpen | `(account: Account) => void` |  | Called by Open account in the work area – a click on a row opens the account there |
| loading | `boolean` |  | Gray rows |
| empty | `boolean` |  | No accounts yet |
| workspace | `string` | `"affectui"` | The workspace in the sidebar – its mark sits white on a black square |
| onNavigate | `(label: string) => void` |  | Called with the label of a sidebar item |
| className | `string` |  | Extra class on the root |

### Keyboard

- Tab: To the company and Filter, the column heads, the table (one stop for all rows), then Previous and Next page
- ↑ / ↓: In the table: the row above or below
- Home / End: In the table: the first or last row on the page
- Enter / Space: On a row: open the account in a tab of its own in the work area
- Enter: On a column head: sort by it – again to turn the order round
- Enter / Space: Open the menu in focus

### Accessibility

- A real table with column headers; the sorted column carries aria-sort; the fit ring reads out as "Fit 92 of 100"
- The company menu shows each company with its mark; Filter says what it's set to
- Rows open each account in a tab of its own in the App Shell's work area; with every tab closed it shows an empty state, and its button folds it away
- Names take their direction from their text (dir="auto"); a name cut short shows in full on hover
- The pager is a nav named Pages; the range is read out as it changes, and the arrows are named Previous and Next page
- The rows are a single Tab stop with arrow keys inside, so a page of 50 rows doesn't take 50 presses to get past
- Messy data stays readable: duplicate ids, a missing name or mark (its first letter stands in), unknown signals (a gray tag), missing numbers (a dash) and fit scores outside 0–100
- Rings show for the keyboard only

### Motion

- Rows and buttons take a soft hover; with prefers-reduced-motion nothing moves

### Responsive

- Tall rows and wide padding on big screens; the table scrolls sideways when the room runs out
- On phones Found gives way and the head moves clear of the sidebar icon
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell and Filter Menu (installed with it)

Related: crm, agent-step-inspector, agents-roadmap, integrations
