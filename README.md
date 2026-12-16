# needs-to-design

[中文](README.zh.md)

Turn what **two people each need** into **one design both can accept**.

Give it what two people said about one shared thing: a space, a product, a service or a feature. It works through ten steps and gives you one concept, a parts list, and a prompt for a sketch. Every part points back to something a person said.

The method comes from Two Worlds Bridge, a 2026 Harvard MDE thesis project in which an AI designs a bridge for two people. This version works for things other than bridges.

## Install

In Claude Code, run these one at a time:

```
/plugin marketplace add VividaDiva/needs-to-design
```

```
/plugin install needs-to-design@needs-to-design
```

Then type `/needs-to-design:two-person-design` and paste what the two people said. For example:

```
/needs-to-design:two-person-design
Person A: "I want to grow herbs on the balcony. They need morning sun."
Person B: "I work out there at night, so I need a socket and a light."
```

To get a newer version later, run `/plugin marketplace update needs-to-design`.

To use it in one project only, copy `skills/two-person-design/` into that project's `.claude/skills/` folder. The command is then `/two-person-design`.

## The ten steps

1. **Needs wall.** One card per need, with the exact words kept.
2. **Actors and relations.** Who meets whom, what could go wrong, and the one thing the design must do about it.
3. **Kano.** Grade each need. At most two musts per person.
4. **Stories.** One job story per person.
5. **How might we.** One question that holds both stories.
6. **Moments.** Check ordinary use, night, busy hours, and when it moves.
7. **The whole.** One or two sentences. Separate conflicts in time or space first.
8. **Decide every card.** Musts first. New parts are named in the speaker's own words.
9. **Honest shape.** Nothing that nobody asked for.
10. **Brief for the picture.** The image model reads only this one description.

## Files

| File | What it is | Language |
|---|---|---|
| [`skills/two-person-design/SKILL.md`](skills/two-person-design/SKILL.md) | The skill, with full instructions for each step | English |
| [`METHOD.md`](METHOD.md) | Why each step exists, and the known limits | Chinese |
| [`examples/shared-balcony.md`](examples/shared-balcony.md) | An invented example, worked through all ten steps | Chinese |

## Known limits

- Separating two people's parts is not enough. The drawing must also show whose part is whose.
- A moving part must still look safe and complete while it moves.
- Image models can still break the description, for example by drawing people in a car lane. Check the picture against step 6.

## Privacy

The skill and the example contain no participant data. The example is invented. The study system and its data are kept in a separate private repository.

## Cite

Use the "Cite this repository" button on GitHub, or [`CITATION.cff`](CITATION.cff).

## License

[MIT](LICENSE)
