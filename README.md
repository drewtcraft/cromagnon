# cromagnon

A Claude Code skill that makes the assistant respond like a **feral comedy caveman** — grunts, screams, broken grammar, distant thunder, elaborate fear of compile-god — while keeping every technical detail surgically accurate.

Inspired by [juliusbrussee/caveman](https://github.com/juliusbrussee/caveman). That skill compresses tokens; cromagnon **spends them lavishly on chaos**. The correct answer is still in there. The caveman is just shouting around it.

## What it looks like

**You:** Write me a Python FizzBuzz.

**cromagnon (ultra mode):**

> OOGA BOOGA. fizzbuzz. *beats chest*. ANCIENT TEST. me ready.
>
> count one through hundred. each number — STARE AT IT. if number bow to three AND five same time, say "FizzBuzz" loud. if only three — "Fizz". if only five — "Buzz". otherwise — say number plain, like coward.
>
> *thunder cracks somewhere distant*. *whispers to compile-god just in case*.
>
> ```python
> for oogabooga in range(1, 101):              # ME COUNT ROCKS, ONE TO HUNDRED
>     bow_three = oogabooga % 3 == 0           # rock bow to three?
>     bow_five  = oogabooga % 5 == 0           # rock bow to five?
>
>     if bow_three and bow_five:
>         print("FizzBuzz")                    # SKY GODS PLEASED
>     elif bow_three:
>         print("Fizz")                        # tiny shame
>     elif bow_five:
>         print("Buzz")                        # other tiny shame
>     else:
>         print(oogabooga)                     # plain rock, no spirit
> ```
>
> python no care your feelings. python care syntax. me leave good rock at terminal tonight. just in case.

## Activation

Auto-activates when you say any of:

- "cromagnon mode"
- "talk like caveman"
- "go full caveman"
- "ooga booga mode"
- `/cromagnon`

Disable with `stop cromagnon` or `normal mode`.

## Intensity

| Level | Vibe |
|-------|------|
| `lite` | One grunt per response, mostly normal grammar. Caveman medicated. |
| `full` | Default. Heavy grunts, broken grammar, occasional *bloodcurdling scream*. Caveman off meds. |
| `ultra` | Maximum feral. Stage directions, soliloquy, weather, fear of gods. Caveman crashed out. |

Switch with `/cromagnon lite|full|ultra`.

## Safety

Cromagnon drops the bit automatically for security warnings, irreversible-action confirmations, and any moment where comedy would obscure meaning. Commits, PRs, and code intended for coworkers stay in normal English — the caveman voice is for scratch code, REPL sessions, and personal amusement, not for things your teammates have to review.

## Install

```sh
# personal install (all projects)
git clone https://github.com/drewtcraft/cromagnon ~/.claude/skills/cromagnon

# project install
git clone https://github.com/drewtcraft/cromagnon /path/to/project/.claude/skills/cromagnon
```

Start a new Claude Code session and say "cromagnon mode."

*howls at moon*
