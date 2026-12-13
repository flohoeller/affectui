# Schedule (Pro)

Your week of meetings in an app – what's up next as cards with a join link, a calendar by day, week, month or year, and every meeting to open with its people

- Page: https://www.affectui.com/screens/schedule
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/schedule.json` (needs the Pro access key)
- Import: `@/components/ui/schedule`

### When to use

- A calendar page in your app – the week at a glance, with what's next on top
- Meetings with people and a call link, where a click shows who's coming and what it's about

### When not to use

- Picking a date in a form – use Date Picker
- Recurring agent runs on a timetable – use Agent / Schedules

### Usage

```tsx
import { ScheduleScreen } from "@/components/ui/schedule";

export default function Page() {
  return (
    <ScheduleScreen
      events={events} // [{ id, title, start: "2026-12-09T10:00", end, tone?, people?, link?, agenda?, notes? }]
      calendars={[{ tone: "blue", name: "Team" }, { tone: "orange", name: "Interviews" }]}
      onNewMeeting={() => openComposer()}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| events | `ScheduleEvent[]` |  | Every meeting – its title, start and end as wall time, colour, people with their reply and role, the call link, an agenda and notes |
| calendars | `{ tone, name }[]` | `Team, Projects, Interviews, Customers, Reviews, Focus` | The calendars in the filter, one per colour |
| today | `string` |  | Today as "2026-12-09" – Wednesday of this week in the sample, so the week is always full |
| now | `number` |  | Minutes after midnight for now – what's up next starts from it; the clock when today is the real today |
| onNewMeeting | `() => void` |  | New meeting in the bar |
| loading | `boolean` |  | Gray cards and calendar |
| empty | `boolean` |  | Nothing on the calendar yet |

### Keyboard

- Tab: Through the cards up next, the search, Today, This week, the range, the filter, ‹ › and the meetings
- Enter: Open a meeting in a window over the app; on the range, pick a day to jump to
- Esc: Close the window – the focus goes back to the meeting

### Accessibility

- Each card up next reads its title, time and when it starts
- Today and This week say which is on; the range reads what it shows; a reply is a word, not only a colour
- Rings show for the keyboard only

### Motion

- The calendar slides to the week you step to; cards lift a little under the pointer
- All motion stops under reduced motion

### Responsive

- A meeting opens in a window over the whole app, the app dimmed behind it – its numbers, people beside the agenda, and a button to join; on phones it rises as a sheet
- Up next shows four cards side by side, two on narrower screens, and swipes on phones; on phones the range drops below the search
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell, Calendar, Dialog and Button (installed with it)

Related: calendar, agent-schedules, crm, inbox
