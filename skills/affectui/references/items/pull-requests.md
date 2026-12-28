# Pull Requests / List (Pro)

A repository's pull requests with a git graph beside them – stacks climb out of main in lanes of their own, with checks, reviews and the size of every change

- Page: https://www.affectui.com/screens/pull-requests
- Section: Screens · App screens
- Install: `npx shadcn@latest add https://www.affectui.com/r/pull-requests.json` (needs the Pro access key)
- Import: `@/components/ui/pull-requests`

### When to use

- The pull requests of a repository – yours, your team's and the ones your agents open
- Teams that stack pull requests: the graph shows what builds on what, right next to the checks and reviews

### When not to use

- What an agent changed inside one pull request – use Diff Timeline
- A branch's history commit by commit – use Commit Trail

### Usage

```tsx
import { PullRequestsScreen } from "@/components/ui/pull-requests";

export default function Page() {
  return (
    <PullRequestsScreen
      repo="web"
      people={people} // [{ id, name, avatar?, agent?, color? }] – "you" is the person looking
      pullRequests={pullRequests} // [{ id, number, title, state, author, branch, base?, label?, checks?, reviewers?, additions?, deletions?, updated }]
      onOpen={(pr) => router.push(`/pulls/${pr.number}`)}
      onNew={() => router.push("/compare")}
    />
  );
}
```

### Props

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| pullRequests | `PullRequest[]` |  | The pull requests – state open, draft, merged or closed; base is the branch it goes into, another pull request's branch makes a stack. Left out, the sample repository plays |
| people | `PrPerson[]` |  | Everyone who opens or reviews – a picture for a person, agent: true and a color for an agent's pixel mark |
| repo | `string` | `"web"` | The repository on top |
| onOpen | `(pr: PullRequest) => void` |  | A row is opened – a click or Enter |
| onNew | `() => void` |  | New pull request on top |
| workspace | `string` | `"affectui"` | The workspace in the sidebar |
| loading | `boolean` |  | Gray rows in place of the list |
| empty | `boolean` |  | No pull requests yet |

### Keyboard

- Tab: Through the tabs, Filter, the search and the rows
- ↑ / ↓: From row to row
- Enter: Open the pull request

### Accessibility

- The list is a table; every row is named with its number, title, author and where the review stands
- The graph is drawing only – the branch and its base are in the row's words
- Rings show for the keyboard only

### Motion

- A pull request stacked while you look grows in on top of its stack: its lane draws up out of the one it builds on with a spark running at its tip, and its dot lands as the line reaches it – the rail from Agent Activity Log
- The newest pull request on top is a bold ring that breathes while its checks run
- Running checks fill a small pie and turn into a green check
- Hover a row and its stack stays lit while the other lanes fade back
- All motion stops under reduced motion

### Responsive

- The graph keeps one width: main and at most two branches next to it, each in a color of its own. More branches at once share the outer line, and their rows name the pull request they build on
- On narrower screens the size of the change steps back, then the checks, then the review
- Dark mode built in: switches when an ancestor (usually <html>) has the class dark or data-theme="dark"

### Requirements

- React 19
- @hugeicons/react
- @hugeicons/core-free-icons
- App Shell, Avatar, Badge, Button, Segmented Control and Tooltip (installed with it)

Related: agent-activity-log, commit-trail, diff-timeline, agent-releases
