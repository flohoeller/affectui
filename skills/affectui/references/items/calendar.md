# Calendar (Pro)

Your meetings by day, week, month or year like a desktop calendar – soft tinted cards with the people and a join link, a line for now and a side panel for the day

- Page: https://www.affectui.com/components/calendar
- Section: Components · Data display
- Install, classic style: `npx shadcn@latest add https://www.affectui.com/r/calendar.json` (needs the Pro access key)
- Install, clean style: `npx shadcn@latest add https://www.affectui.com/r/calendar-clean.json` (needs the Pro access key) – lands as `calendar-clean.tsx`, import from `@/components/ui/calendar-clean` – its docs: `calendar-clean.md`
- Import: `@/components/ui/calendar`

### When to use

- Showing meetings and bookings by day, week, month or year, like a desktop calendar
- Letting people see who is in a meeting and join it straight from the calendar
- A day at a glance with the picked meeting's details next to it

### When not to use

- Agent work over weeks and months as lanes – use Agent Roadmap
- Agent tasks fitted into a week of usage-limited sessions – use Scheduled Runs
- Picking a single date in a form – use Date Picker

### Usage

```tsx
import { Calendar, type CalendarEvent } from "@/components/ui/calendar";

const events: CalendarEvent[] = [
  {
    id: "standup",
    title: "Standup",
    start: "2026-02-04T09:00",
    end: "2026-02-04T09:15",
    tone: "blue",
  },
  {
    id: "review",
    title: "Design critique",
    start: "2026-02-04T14:00",
    end: "2026-02-04T15:00",
    tone: "violet",
    people: [{ name: "Lena Brooks", avatar: "/avatars/lena.jpg" }, { name: "Noah Kim" }],
    link: { label: "Join Google Meet", href: "https://meet.google.com/abc-defg-hij" },
  },
];

export function Meetings() {
  return <Calendar events={events} />;
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| events | `CalendarEvent[]` |  | { id, title, start, end, tone?, people?, link? } – start and end as YYYY-MM-DDTHH:mm |
| tone | `"blue" \| "orange" \| "teal" \| "red" \| "violet" \| "gray"` |  | A meeting's color – blue when left out |
| people | `{ name: string; avatar?: string }[]` |  | Who is in it – avatars on the card (initials without a picture), the full list in the day view's side panel |
| link | `{ label?: string; href: string; icon?: ReactNode }` |  | The join link at the bottom of the card – reads Join where the card is narrow |
| date / onDateChange | `string / (date: string) => void` |  | The day shown – today when left out; ‹, › and Today move it by a day, week, month or year |
| view / onViewChange | `"day" \| "week" \| "month" \| "year"` |  | The view shown – the week when left out |
| days | `5 \| 7` |  | The whole week or Monday to Friday – 7 when left out |
| startHour / endHour | `number` |  | The hours on the grid – 8 to 18 when left out; meetings outside are cut to them |
| today | `string` |  | Where the pink line for now is – the real today when left out |
| onEventClick | `(event: CalendarEvent) => void` |  | A click on a meeting's title – makes titles buttons in the week view too |
| bar | `boolean` | `true` | The bar with the range, the views, ‹ › and Today – turn it off when your page has its own; ‹ › then sit in the corner of the grid |
| className | `string` |  | An extra class on the root |

### Keyboard

- Tab: Through the views, ‹ Today ›, then the meetings, days and join links
- Enter / Space: Pick a view, open a day or month, or show a meeting in the side panel

### Accessibility

- The views are a radio group; Today is disabled while you're on today
- Every day in the month and year views is a button whose label says the date and how many meetings it has
- Titles are read as text, never as HTML; names keep their own direction
- A focus ring shows only for the keyboard

### Motion

- Meetings fade in one after another; stepping slides the next day, week, month or year in from the side it comes from
- Reduced motion shows everything at once

### Responsive

- Fills its container's width; the week scrolls sideways and the hours up and down, with the days and hours kept in view
- Three or more meetings at once fan out, each a step further in; pointing at one brings it to the front
- The month view drops the times when narrow and shows a dot per meeting on phones; the year view goes from four months a row to two
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Notes for AI

- Keep titles short – cards wrap to two lines and the month view shows one
- Give a link only to meetings people join online; its label is the one place to name the tool
- Pass today when you render on the server so the line for now matches the user's day

### Requirements

- React 19

Related: date-picker, agent-roadmap, scheduled-runs
