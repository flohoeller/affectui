# Team Grid (Pro)

Six agents in glass-edged tiles around your logo, each with its own pixel mark, with hatched empty seats fading out and two named cursors

- Page: https://www.affectui.com/illustrations/team-grid
- Section: Illustrations · Card illustrations
- Install: `npx shadcn@latest add https://www.affectui.com/r/team-grid.json` (needs the Pro access key)
- Import: `@/components/ui/team-grid`

### When to use

- Feature cards and sections about agent teams, orchestration, roles or permissions
- Pages about adding agents, where the empty seats hint at room for more

### When not to use

- Showing your real agents – the scene is one decorative image, not a list
- Very small spots under about 240px, where the cursor names get too small to read

### Usage

```tsx
import { TeamGrid } from "@/components/ui/team-grid";

export function FeatureCard() {
  return (
    <article style={{ maxWidth: 480 }}>
      <TeamGrid
        agents={[
          { name: "Research" },
          { name: "Data" },
          { name: "Coder" },
          { name: "Support" },
          { name: "Scout" },
          { name: "Planner" },
        ]}
        cursors={["Owner", "Agent Manager"]}
        logo={<YourLogo />}
      />
      <h3>A team of agents</h3>
      <p>Give every job its own agent and keep them in one place.</p>
    </article>
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| agents | `TeamGridAgent[]` |  | Six agents, row by row from the top left – each { name, color? }. The name gives the agent its own pixel mark; without a color it gets one of six. A sample team by default |
| cursors | `[string, string]` | `["Owner", "Agent Manager"]` | Names on the two cursors, left then right. The labels grow outward, away from the agents |
| logo | `ReactNode` |  | Your mark in the middle tile, e.g. an SVG that uses currentColor – the affectUI mark by default |
| label | `string` |  | Accessible description – by default built from the names |
| className | `string` |  | Extra class on the root, e.g. for width or margins |

### Accessibility

- Exposed as one image with a descriptive label; agents, logo and cursors are hidden from screen readers
- Nothing in the scene is interactive

### Motion

- A still picture – nothing moves

### Responsive

- Transparent background, so it sits on any light or dark surface
- Keeps its proportions and scales to the width of its container – every size is in container units
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
