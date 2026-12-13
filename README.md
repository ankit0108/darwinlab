# Project Darwin

**Can AI evolve?** And if it can, what would that even look like?

Project Darwin (`darwinlab`) is an open project for exploring that question together, in plain language, with anyone who is curious.

> **This is a learning-in-public project.** It was started out of curiosity, not by experts. We don't know the answers yet, and we don't even know the right questions for sure. There is no code yet. If you're curious too, you're in the right place.

---

## Why this project exists

Life on Earth changed over billions of years, from single cells to animals to people, with nobody designing it. That process is called evolution.

Now we have AI. It's natural to ask: could AI change and grow on its own like that? Some people think yes, some think no, and many haven't thought about it at all. We want to find out by asking questions, reading, arguing, and later running small experiments that anyone can repeat.

## The first question: what would "evolution" even mean for AI?

Words like *birth*, *death*, *parents* and *genes* were made to describe living things. They might not fit AI at all. So before building anything, we want to map out what "AI evolving" could actually mean.

Here are some starting ideas. None of them is the answer. They're here to be argued with, improved, or replaced.

| Idea | What it might look like | Open question |
| --- | --- | --- |
| **Copying with small changes** | Programs make copies of themselves, each copy slightly different, and the ones that work better stick around. This is closest to how living things evolve. | Is this how AI would actually change, or just a copy of the biology story? |
| **Learning** | One AI model gets better through training, with no copies and no "generations". | Is getting better by learning the same thing as evolving? |
| **Building the next AI** | AI helps design or train the AI that comes after it. | If AI makes its successors, who is really doing the evolving? |
| **Rewriting itself** | One AI system changes its own code or instructions over time. | Does one system changing count as evolution, or only a population? |
| **Ideas spreading** | Code, prompts or tricks get copied from one AI system to another, more like culture spreading between people than genes. | Can evolution happen in ideas rather than in "bodies"? |
| **Something else?** | An idea nobody has written down yet. | What are we missing? |

If you have a different idea, or think one of these is wrong, please [start a discussion](../../discussions).

## Pick a side

Before your first contribution, you say where you stand:

- 🟢 **Possible:** AI can evolve in some real, meaningful sense.
- 🔴 **Not possible:** it can't, or "evolution" is the wrong word for what AI does.

Since we don't yet agree on what evolution means for AI, your stance also says **what you mean by it**.

You can **switch sides any time**, with a short note on what changed your mind. Changing your mind is celebrated here, never mocked. Discussions judge reasons, not sides.

Your stance is a small public file in the repo:

```yaml
# stances/<your-github-username>.yml
side: possible          # or: not-possible
what_i_mean_by_evolution: In my own words.
why: A few sentences on why you think so.
would_change_my_mind: What could make you switch.
switches:               # newest first
  - date: 2027-01-15
    new_side: not-possible
    reason: What changed your mind, with a link to the discussion.
```

- **If you use GitHub:** open a pull request adding your stance file. It counts as your first contribution.
- **If you don't:** fill in a short form and we'll add your stance for you. *(Form coming soon.)*

Over time, the record of who changed their mind, and why, becomes one of the things we learn.

## Get involved

You don't need to be a programmer or an expert. Questions are contributions too.

| If you are... | You could... |
| --- | --- |
| **Curious** | Take a side, ask questions, suggest a new meaning of "evolution" for AI. |
| **A reader or researcher** (biology, AI, philosophy, anything) | Share papers or articles, and explain them in plain words for everyone else. |
| **A coder** | Later on, help turn the best ideas into small experiments anyone can run. |

**Ways to start today:**

1. Star and watch the repo to follow along.
2. Join the conversation in [GitHub Discussions](../../discussions).
3. Take a side (see [Pick a side](#pick-a-side)).

A contributing guide and code of conduct are on the way.

## Roadmap

Milestones are set by what we finish, not by dates.

A step-by-step research plan (`RESEARCH_PLAN.md`) is coming soon. It starts from the basics and levels up gradually, so you can learn alongside the project.

**Milestone 1: Map the meanings**

- [ ] One discussion for each meaning of "AI evolution" in the table above, plus any new ones people add
- [ ] A plain-language glossary, so nobody has to already know the jargon
- [ ] A reading list, each item with a short plain summary
- [ ] Stance files from the first contributors

**Milestone 2: Pick questions we can test**

- [ ] Choose a few meanings the community finds most interesting
- [ ] For each, describe a small experiment that could tell us something, and what result would change people's minds

**Later: build**

Only once we know what we're testing. For example, a tiny simulation where simple programs copy themselves with small changes, to see what happens over many rounds. These are examples, not promises: the experiments will follow whatever Milestones 1 and 2 decide.

## Versions and changes

Everything in this project, including research notes and stance files, is kept in **git**: a tool that records every change, who made it and why. Nothing is ever lost, and any change can be undone.

**How a change gets in:**

1. Make your change on your own copy of the repo (a *fork* or a *branch*).
2. Open a **pull request**: a proposed change that others can read and comment on.
3. Once someone has reviewed it, it is merged into the `main` branch.

**Version numbers** look like `1.4.2` and follow [semantic versioning](https://semver.org):

| Number | Goes up when... | Example |
| --- | --- | --- |
| First (major) | Something changes in a way that could break what people built on it | `1.4.2` to `2.0.0` |
| Second (minor) | Something new is added and nothing breaks | `1.4.2` to `1.5.0` |
| Third (patch) | A small fix | `1.4.2` to `1.4.3` |

While the version starts with `0`, the project is still finding its shape and anything can change.

**Current version: `0.0.1`** (pre-release: documents only, no code yet).

Each version will be marked with a git *tag* and a GitHub release, and a `CHANGELOG.md` file will list what changed in each version in plain words. *(Changelog coming with the first release.)*

## Installation

Nothing to install yet. Watch the repo to know when the first experiment lands.

## Others who have explored this

People have studied pieces of this question for decades, in fields called *artificial life* and *evolutionary computation*. Projects like Tierra, Avida, Lenia and the Darwin Gödel Machine are good starting points. We'll add plain summaries of these to the reading list as we learn.

Project Darwin is an independent community project. It is **not affiliated** with the Darwin Gödel Machine or any other project named "Darwin".

## Safety

If we ever run experiments where AI systems copy or change themselves, they will run only inside strict sandboxes: no internet access, no real money, and a hard limit on computing power. We'll write the safety rules down before any such experiment is added.
