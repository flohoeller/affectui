# Screen Reveal (Pro)

An app screen that plays itself in like a product film – in close on the logo, its menu and cards arriving on cue, then a pull back to the whole screen

- Page: https://www.affectui.com/illustrations/screen-reveal
- Section: Illustrations · Product scenes
- Install: `npx shadcn@latest add https://www.affectui.com/r/screen-reveal.json` (needs the Pro access key)
- Import: `@/components/ui/screen-reveal`

### When to use

- The hero or product section of a landing page that shows your app – it plays in the moment it scrolls into view
- Launch pages and changelogs that introduce a new screen

### When not to use

- Inside the app itself, where people want to start working right away
- Screens that are shown again and again in one visit – it plays once per mount

### Usage

```tsx
import { ScreenReveal } from "@/components/ui/screen-reveal";

export function Hero() {
  return (
    <ScreenReveal zoom={1.75}>
      <div className="app">
        <nav>
          <Logo data-reveal="rail" />
          {menu.map((item) => (
            <MenuIcon key={item.id} icon={item.icon} data-reveal="rail" />
          ))}
        </nav>
        <main>
          <h1 data-reveal="title">Usage</h1>
          <ChartCard data-reveal="rise" />
          <TableCard data-reveal="rise" />
          <Tabs data-reveal="after" />
        </main>
      </div>
    </ScreenReveal>
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| children | `ReactNode` |  | The screen. Mark its parts with data-reveal: rail, title, rise or after |
| focus | `{ x: number; y: number }` | `{ x: 0, y: 0 }` | The point the camera zooms on, in px from the screen's top left – the default corner keeps the side menu's left edge in view |
| zoom | `number` | `1.75` | How close the camera starts – 1 is the whole screen |
| duration | `number` | `2800` | Length of the whole film in ms; every part's timing scales with it |
| trigger | `"view" \| "mount"` | `"view"` | Play when the screen first scrolls into view, or right away |
| replayKey | `string \| number` |  | Change it to play the film again |
| onDone | `() => void` |  | Called once the film has ended |
| className | `string` |  | Extra class on the frame – give it a size, border and radius |

### Accessibility

- The screen is in the page from the start – only its look is animated, so screen readers and keyboards reach it as usual
- Reduced motion shows the screen as it is, with no film

### Motion

- The camera starts in close on the top left corner (or the focus point) out of a blur, drifts slowly out, then pulls back to the whole screen
- rail: each icon slides out of its own slot from the left, past its place and back, top to bottom – clipped to its slot, so it never shows beside the menu
- title: wipes in from the left out of a blur · rise: rises and sharpens, one card after another · after: comes up from below as the camera settles
- The frame stays where it is – only the screen inside moves, so its corners and border never change

### Responsive

- The frame clips the screen – lay the screen out at its full width and let the frame cut it off, or give it a fade with a mask
- Parts are counted in document order, so a menu staggers top to bottom

### Requirements

- React 19

Related: agent-mode, project-flow
