# Wallet (Pro)

A wallet with a colored card for each account – pick a card and the pocket shows its balance instead of the total, with adding and moving money below

- Page: https://www.affectui.com/components/wallet
- Section: Components · Cards
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/wallet.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/wallet-clean.json` (needs the Pro access key) – lands as `wallet-clean.tsx`, import from `@/components/ui/wallet-clean` – its docs: `wallet-clean.md`
- Import: `@/components/ui/wallet`

### When to use

- The balance menu of a billing, banking or AI product, opened from the header
- A person has two to four accounts and wants the total and each single balance at a glance

### When not to use

- Many accounts or transactions – use Data Table
- One number and how it changed – use Stat Card

### Usage

```tsx
import { Wallet, WalletIcons } from "@/components/ui/wallet";

export function Assets() {
  return (
    <Wallet
      accounts={[
        { id: "workspace", name: "Workspace", balance: 24860.4, tone: "pink", icon: WalletIcons.wallet, description: "Plan, seats and invoices", href: "/billing" },
        { id: "agents", name: "Agent budget", balance: 8215.75, tone: "violet", icon: WalletIcons.budget, description: "What your agents may spend", href: "/agents/budget" },
      ]}
      actions={[
        { id: "deposit", label: "Add funds", icon: WalletIcons.deposit, primary: true, onSelect: deposit },
        { id: "withdraw", label: "Withdraw", icon: WalletIcons.withdraw, onSelect: withdraw },
      ]}
      convert={{ code: "EUR", rate: 1.16, digits: 2 }}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| accounts | `WalletAccount[]` |  | id, name, balance, tone, icon, title, description, href or onOpen. The first four get a card, the others show their balance in their row; all count toward the total |
| actions | `WalletAction[]` | `[]` | Buttons under the wallet; primary fills one, iconOnly shows just its icon, after the ones with text |
| currency | `string` | `"USD"` | ISO code of the balances |
| locale | `string` | `"en-US"` | How numbers are written |
| convert | `{ code, rate, digits?, icon? }` |  | Second line with the amount in another currency; rate is the price of one unit |
| totalLabel | `string` | `"Total balance"` | Label in the pocket while no card is picked |
| rowsLabel | `string` | `"Accounts"` | On the switch that folds the account rows out and in |
| defaultOpen | `boolean` | `false` | Account rows folded out from the start |
| onOpenChange | `(open: boolean) => void` |  | The rows were folded out or in |
| defaultHidden | `boolean` | `false` | Balances hidden from the start |
| onHiddenChange | `(hidden: boolean) => void` |  | The eye was pressed |
| onPick | `(id: string \| null) => void` |  | A card was picked, or put back |

### Keyboard

- Tab: Moves through the cards, the eye, the actions and the accounts
- Enter / Space: Picks a card or puts it back, folds the accounts out or in, or presses the button

### Accessibility

- Cards are toggle buttons with aria-pressed; the balance is announced when it changes
- Hidden balances are not in the page at all – screen readers hear “Hidden”

### Motion

- Cards slide out of the wallet once, a picked card lifts and the digits roll. With reduced motion everything stands still

### Responsive

- Fills its container up to 340px

### Requirements

- React 19

Related: profile-menu, stat-card, usage-meter
