# Source Map (Pro)

What a model pulled out of a document, with a line from every typed field to the words it came from – and "Not in input" where it would otherwise have to guess

- Page: https://www.affectui.com/components/source-map
- Section: Components · Agents
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/source-map.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/source-map-clean.json` (needs the Pro access key) – lands as `source-map-clean.tsx`, import from `@/components/ui/source-map-clean` – its docs: `source-map-clean.md`
- Import: `@/components/ui/source-map`

### When to use

- Showing what a model pulled out of an email, a chat or a contract, and where in the text each value stands
- Extraction people have to trust – invoices, orders, contracts – where every value should point back to its words
- Making "no guessing" visible: a field the text doesn't hold says Not in input instead of a made-up value

### When not to use

- Showing how a decision turns into an action, with rules in between – use Decision Loop
- Sending requests to the agents that handle them – use Agent Router
- Citing sources under an answer in a chat – use a citations or sources list

### Usage

```tsx
import { SourceMap, type SourceDoc } from "@/components/ui/source-map";

const docs: SourceDoc[] = [
  {
    id: "invoice",
    source: { name: "Gmail", logo: <GmailLogo /> },
    title: "Invoice INV-20418 – November retainer",
    meta: "billing@northwind.example · Nov 30",
    text: "Please find attached invoice INV-20418. The total due is $4,280.00, payable by December 15, 2026.",
    fields: [
      { id: "invoice", label: "invoice_no", type: "string", value: "INV-20418", quote: "invoice INV-20418" },
      { id: "amount", label: "amount", type: "number", value: 4280, quote: "$4,280.00" },
      { id: "due", label: "due_date", type: "date", value: "2026-12-15", quote: "December 15, 2026" },
      { id: "po", label: "po_number", type: "string" }, // no quote → Not in input
    ],
  },
];

export function Extraction() {
  return <SourceMap docs={docs} model={{ id: "field-extractor", name: "Field extractor" }} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| docs | `SourceDoc[]` |  | { id, title, text, fields, source?, meta? } – shown one after another |
| docs[].fields | `SourceField[]` |  | { id, label, type, value?, quote?, from?, flag? } – a quote that isn't in the text, or none, shows Not in input – unless from says where the agent looked it up |
| docs[].fields[].from | `FieldOrigin` |  | { source, logo?, call?, record? } – the system the agent looked the value up in, the call it made and what came back |
| docs[].fields[].flag | `{ fixed? }` |  | Marked wrong by a person – the value is struck through, the right one shows beside it |
| model | `{ id, name, subtitle? }` |  | The model that reads them – its pixel mark comes from id |
| autoPlay | `boolean` |  | Fills the fields and moves on to the next document by itself – on by default; reduced motion shows them all |
| selected | `string \| null` |  | The field picked – it stays lit, and the document stays |
| onSelect | `(field, doc) => void` |  | A click on a field – makes the fields buttons you can pick |
| onFill | `(count, doc) => void` |  | Each time a field fills – how many are there now, so a panel beside it can follow along |
| className | `string` |  | An extra class on the root |

### Accessibility

- Each field is a button named with its key, its value and where it came from – "due_date: 2026-12-15, from the input", "account_id: ACME-0042, looked up in CRM" – or "not in input"
- With onSelect the fields are pressed buttons – the picked one says so
- Focusing a field lights its words and its line like pointing at it, and a long text scrolls them into view
- A long document's text is a scroll area of its own you can reach with Tab
- Pause stops the loop; paused, Previous and Next step through the documents
- Once a document is read it's announced – "Invoice INV-20418: 5 of 6 fields found in the input"
- A focus ring shows only for the keyboard

### Motion

- The fields fill one by one: their words take the field's colour, a soft line draws from the words to the field and the value blurs in
- Pointing at a field or its words fades the rest; the next document waits until you let go
- The next document blurs in over the last, and the model's mark twinkles while it reads
- Reduced motion shows every field at once and keeps it still
- The classic style has rounder cards – the document and the fields as gray trays with white cards on them –, pill-shaped tags and firmer type – the same behavior as the clean one

### Responsive

- Fills its container's width; below 640px the cards stack and the lines step aside – the colours still pair words and fields
- A long document scrolls inside its card, with a soft fade where more waits below; in a narrow card the type steps aside so the value keeps its room
- Long names, keys and values end in … and show in full on hover
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Give every field the exact words it came from as quote – the line and the mark depend on finding them in the text
- Leave quote out when the value isn't in the text; don't fill value with a guess – if the agent fetched it from another system, say where with from
- Keep fields in reading order where you can, so the lines cross less

### Requirements

- React 19

Related: extraction-review, decision-loop, agent-router, decision-table
