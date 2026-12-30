# Socratic Founder

An AI agent skill that works through a business idea with you, Socratically. It asks one question at a time, pushes back with facts and examples, researches alongside you, and ends with a verdict: kill, park, test or build. The verdict and next step are written to a file.

Ideas are rated on nine dimensions (Problem, Demand, Edge, Wedge, Money, Reach, Moat, Build, Founder) by the strength of the evidence behind them, not by how good they sound. Lenses from Paul Graham, Rob Fitzpatrick (The Mom Test), Peter Thiel, Alberto Savoia, Eric Ries and others are built in, with sources in [`SOURCES.md`](skills/socratic-founder/SOURCES.md).

**See it in action:** [three fictional ideas](examples/README.md), one for each main verdict, each with a session excerpt and the full idea file:

- **Kill:** [a text-message waitlist for dental cancellations](examples/ideas/chair-filler.md). The feature already exists, and the problem is smaller than assumed.
- **Test:** [AI-assisted insurance-denial appeals for independent practices](examples/ideas/second-look.md). Contrarian belief checked against data, a legal pushback, and pass marks set in advance.
- **Park:** [fixed-price heat pump replacement](examples/ideas/furnace-swap.md). A "who tried this before" pushback and dated triggers to revisit.

It follows the open [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md`), so it isn't tied to one tool.

## Install

**In an agent that supports Agent Skills,** copy the skill folder into the skills directory your tool reads. The common cross-tool location is `.agents/skills/` in a project, or `~/.agents/skills/` for all projects:

```sh
git clone https://github.com/maheshmmasale/socratic-founder.git
mkdir -p ~/.agents/skills
cp -R socratic-founder/skills/socratic-founder ~/.agents/skills/
```

Some tools use their own folder instead; check your tool's docs for where it looks for skills.

**In any chat assistant,** paste the contents of `SKILL.md` into its custom instructions (or a project's instructions) and attach `idea-template.md`. Without file access, it gives you the idea file to save yourself.

## Use

1. Create a folder for your ideas. A private git repo is recommended, since your ideas stay in it. Don't copy `examples/` into it; if you cloned this repo to use as your ideas folder, delete `examples/` first.
2. Start your agent there and say "I have an idea", or invoke the skill by name (`socratic-founder`).
3. Answer one question at a time. You can say at any point:

| Say | To |
|-----|----|
| `map` | See the idea map |
| `just tell me` | Get the partner's direct opinion |
| `look it up` | Research the current point now |
| `argue against me` / `argue for me` | Have it take a side hard |
| `skip` | Mark the point unknown and move on |
| `wrap up` | Go to the verdict |
| `resume <idea>` | Continue a saved idea |

At the end of a session, the skill writes `ideas/<idea>.md` from the template. It also keeps a one-row-per-idea summary table in `README.md` and commits both files.

## Credits

The method is modelled on Jane Street's [`socratic-tutor`](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md) skill (MIT). Quotes are attributed in `SOURCES.md`, with how carefully each was checked.

## License

MIT
