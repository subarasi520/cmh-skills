# CMH Skills: Corpus–Model–Human verification

[中文说明](README.zh-CN.md)

**Version 1.1.0** · [Changelog](CHANGELOG.md)

An [Agent Skills](https://agentskills.io) skill and a small Python toolkit for research in the
humanities and social sciences that has to work through large amounts of text: language models
read archival records, newspapers, letters, literary works, court records, interview transcripts
and other texts item by item, and classify, code, date or judge them. History, literature,
linguistics, philosophy and intellectual history, religious studies, art history, law, media
studies, sociology, political science: wherever a claim rests on reading many texts one by one,
it applies. Many projects in the digital humanities and in AI for the humanities are of this kind. It
gives your agent a workflow, templates and scripts so that the results can be checked, and it
says what people have to do themselves.

It works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Cline, Amp and
other agents that read `SKILL.md` skills. The scripts are plain Python 3.11+ (standard library
only) and also work without an agent.

## Start in 30 seconds

```bash
npx skills add https://github.com/subarasi520/cmh-skills --skill cmh-corpus-verification -g
```

This needs Node.js 22.20 or later. The installer asks which of your agents to install to. Leave
out `-g` to install into the current project only.

Or give this to any AI agent that can run shell commands:

```text
Install the cmh-corpus-verification skill for me. If Node.js 22.20 or later is available, run: npx skills add https://github.com/subarasi520/cmh-skills --skill cmh-corpus-verification -g -y. Otherwise clone https://github.com/subarasi520/cmh-skills and copy its folder skills/cmh-corpus-verification into the folder you load skills from (~/.claude/skills/ for Claude Code; ~/.agents/skills/ for Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode and most others). Then tell me where it is installed and the version written in its SKILL.md.
```

Already installed? Update with:

```text
Update the cmh-corpus-verification skill. If it was installed with the skills CLI, run: npx skills update cmh-corpus-verification -g -y. If it was copied from a clone, run git pull in the clone and copy skills/cmh-corpus-verification again. Then tell me the version written in its SKILL.md.
```

Then just tell your agent:

```text
I have a collection of 19th-century merchants' letters, each with a date, and want to find out from which year telegraphic money transfers are mentioned. Plan the study with the CMH workflow and tell me what I have to do at each step.
```

"How to use it" below goes through the steps.

## How to use it

### Have three things ready

1. **A corpus**: digitised text, each item with its source and, ideally, a date. Archival records,
   newspapers, letters, diaries, local gazetteers, court records, novels, poetry, scriptures,
   interview or oral-history transcripts and open-ended survey answers all work. Scanned pages must
   be turned into text first (OCR), and the transcription should be spot-checked.
2. **A research question**: what is to be read from each item (a category, a theme, a stance, a
   sense of a word, a type of event), and how the readings add up to a claim (the earliest
   instance, shares per group, presence or absence, a comparison, or a variable in a statistical model).
3. **People**: at least two who can independently apply the same written definition. They label
   far fewer items than the whole corpus, but they cannot be left out.

### Step by step

Each step says what you do and what you can say to your agent. The agent follows the workflow in
the skill and stops at each checkpoint that needs your decision.

1. **State the question.** Tell the agent: "I have a collection of ... and want to find out ....
   Plan the study with the CMH workflow and tell me what I have to do at each step." Together you
   fix the unit of analysis, the property to judge, the claim type and the observation window.
2. **Write the definitions; you approve them.** "Draft a codebook for my question, with a
   definition, positive examples, negative examples and borderline cases for each class." You read,
   edit and approve each entry. The judging script will not use a definition that is not approved.
3. **Let people try first.** "Draw 200 random items and make blind sheets for two annotators."
   When the sheets come back: "Compute agreement by class and tell me where the annotators disagree
   most." If people cannot agree on a class, fix its definition before going on.
4. **Freeze the protocol.** "Freeze the definitions, prompts and triage rules, and write down what
   each possible result would mean." If a frozen file is changed later, the checks will catch it.
5. **Let the model judge, then review.** "Judge every instance with the judge configuration, then
   send the claims the triage rules flag to the audit layer."
6. **Measure and correct with human labels.** "Draw another random sample and make blind sheets."
   When they come back: "Use this sample to measure the error rate of each layer and correct the
   shares per group."
7. **Check the numbers, then write.** "Check that every number in this manuscript can be traced
   to a results file."

### Uses across disciplines

The examples below show how the workflow is used; they are not completed studies. The claim type
in the first column decides which error matters most; see
`skills/cmh-corpus-verification/references/scenarios.md`.

| The claim you want | Examples | What to watch most |
|---|---|---|
| **Earliest instance** (dating) | History: in a collection of 19th-century merchants' letters, the first year a telegraphic money transfer is mentioned.<br>Linguistics: the year from which a word carries a new sense.<br>Art history: the earliest treatise that discusses a painting technique as a technique in its own right. | One false positive pulls the date earlier, so a person confirms every early hit. If the earliest instance falls in the first year of the corpus, it can only be reported as "no later than". |
| **Shares per group** (proportions, trends) | History: among the disasters recorded in local gazetteers, the shares of floods, droughts and locusts per period.<br>Literature: the share of first-person narration in short stories per decade.<br>Religious studies: the share of sermon passages about the afterlife per period. | One class judged wrong systematically. Measure agreement per class and correct each group's share with a random sample labelled by people. |
| **Presence or absence** | Intellectual history: whether a question was discussed at all in the writings of a period.<br>Legal history: whether court decisions of a period ever cite a certain kind of reason. | Misses. Report only "not observed", with a miss rate measured on a random sample of the items judged negative. |
| **Comparison between groups** | Media studies: the stance of newspapers in two countries on the same event.<br>Literature: how two writers talk about money in their letters.<br>Translation studies: how two translations of the same work render forms of address. | Does the model judge both groups equally well? Measure human–model agreement in each group (each language, writer or newspaper); otherwise the comparison may measure the model, not the groups. |
| **A coded variable in a statistical model** | Sociology: open-ended answers to "why did you not vote?", coded and entered into a regression with age and education.<br>Economic history: contracts coded by type of transaction and analysed together with prices. | Measurement error carries into the coefficients. Keep a random subsample coded by people, correct with it, and report the uncorrected and corrected results side by side. |

Whatever the discipline, people do the same things: define the object, approve the definitions,
label blind samples, rule on boundary cases and sign off the conclusions. See "What people have to
do" below.

## Our position

We do not trust language models. We still want them to do reliable work.

CMH does not make a model trustworthy. It arranges the work so that trust is not needed:

- every claim rests on an instance retrieved from a corpus, never on what a model remembers;
- every model layer is measured against blind human judgments;
- every reported result carries the tier of its evidence and the measured error rate of that tier;
- where the evidence is not enough, no claim is made.

## The CMH model

CMH divides verification among the **corpus**, the **models** and the **people**.

```mermaid
flowchart LR
    N["Corpus nominates candidates<br/>(scan or closed list)"] --> R["Code retrieves<br/>dated instances"]
    R --> J["Judge layer<br/>labels every instance"]
    J --> G["Aggregate<br/>claim points at its evidence;<br/>no evidence, no claim"]
    G --> T["Triage by stated rules<br/>+ random spot check"]
    T -->|"flagged or sampled"| A["Audit layer<br/>a differently configured model"]
    T -->|"not sent to review"| TT[("One results table<br/>tier + measured error rate")]
    A --> TT
    H["People: define the object, approve definitions,<br/>give blind labels, rule on boundary cases"]
    H -.->|measure| J
    H -.->|measure| T
    H -.->|measure| A
    H -.->|rulings| TT
```

### Mechanisms

| Mechanism | What it does | What it prevents |
|---|---|---|
| Corpus nomination | candidates come from scanning the corpus or from a closed list used in full; models only classify them, or enumerate where the corpus cannot nominate | a candidate list limited to what someone happened to remember |
| Retrieval by code | code fetches instances with dates and context; models are never asked for dates, sources or examples | dates and examples invented from model memory |
| Judge layer | one model call per instance against a reviewed definition; every call kept in an append-only ledger | silent re-runs, lost outputs, mixed prompt versions |
| Aggregation with abstention | a claim points at the instance it rests on; without one, the unit gets no claim; values at the edge of a source's time window are marked as bounds | answers for every unit whether or not evidence exists; trends that are only window arithmetic |
| Triage by stated rules | written rules (short or ambiguous forms, window edges, isolated early hits, single supporting instances) send claims to review, plus a seeded random sample of the rest | relying on model confidence, which cannot flag confident errors |
| Audit layer | a differently configured model re-reads the claims sent to review; its false overturns are measured too | self-confirmation, and blind faith in a stronger model |
| Human yardstick | blind, independent labels, first among people, then for every layer, by language and class | model numbers with nothing to be read against |
| Adjudication | the researcher rules on cases that depend on what the research object is, and records the ruling | boundary questions settled by accident or by majority |
| Evidence tiers | each claim carries the strength of its evidence; a lower tier never overrides a higher one; search counts give bounds only | weak evidence presented as strong |
| Frozen protocol | definitions, prompts, rules and decision rules are hashed and the lock committed before evaluation | rules adjusted after seeing results |
| One results table, checks and instruments | every number comes from one table; written checks and diffs run on every rebuild; read-only views (funnel, agreement, cost, ...) are recomputed | cross-wired rows behind "all tests pass", overwritten manual inputs, hand-computed numbers |

## What people have to do

| Who | Task | When |
|---|---|---|
| Researcher | define the unit, the property judged, the claim, the observation windows | before anything runs |
| Researcher | decide what each source can support (evidence tiers) | before anything runs |
| Researcher | read and approve every definition or codebook entry | before models use them |
| Two or more annotators | label a blind pilot independently, so human agreement is known per class | before choosing a model |
| Researcher | freeze the protocol, including what each possible result will mean | before the evaluation run |
| Two or three readers | label the outputs of every condition blind, as the ground truth for every layer | after the pipeline runs |
| Researcher | rule on boundary cases and record the rulings | whenever they come up |
| Researcher | sign off the results and the wording of every claim | before publication |

When given the files to check against, the scripts refuse some shortcuts: definitions not marked
approved, protocol files changed since they were frozen, sheets that would show model answers or
sources, a key folder inside the sheet folder. Nothing in the code can do these tasks for you.

## Do not use it for

- statistics that need no instance reading (frequencies, collocations, embeddings);
- tasks where trained people cannot agree: fix the definition first;
- facts no corpus attests: model memory is not evidence;
- decisions about individual people (clinical, legal, hiring, moderation, surveillance);
- material you are not allowed to process (copyright, terms of use, personal data, ethics approval);
- projects with no human time at all.

`skills/cmh-corpus-verification/references/scenarios.md` explains what changes for each kind of claim.

## Manual installation

Copy the folder `skills/cmh-corpus-verification` (not the whole repository) into the folder your
agent loads skills from:

| Agent | All projects | One project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Cline, Amp and others (the shared folder the skills CLI uses) | `~/.agents/skills/` | `.agents/skills/` |
| Other agents | see the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) or your agent's documentation | |
| Agents without skill support | ask the agent to read `skills/cmh-corpus-verification/SKILL.md` and follow it | |

```bash
git clone https://github.com/subarasi520/cmh-skills.git
cp -r cmh-skills/skills/cmh-corpus-verification ~/.agents/skills/     # or ~/.claude/skills/
```

## Try it offline

The toy example runs the complete workflow on a synthetic corpus in a few seconds. Keyword
stand-ins replace the models, and three readers are simulated.

```bash
python3 examples/toy/run_example.py
python3 -m unittest discover -s tests
```

For a real study, copy `skills/cmh-corpus-verification/templates/` into your project, fill in the
protocol, and follow `references/workflow.md`. Connect the judge to any model with an
OpenAI-compatible endpoint (a local server or a hosted API) or to any command-line program.

## Repository layout

```
skills/cmh-corpus-verification/
  SKILL.md, SKILL.zh-CN.md      the skill (English for agents; Chinese version alongside)
  references/                   workflow, scenarios, evidence, annotation, statistics, failure patterns (EN + ZH), glossary
  templates/                    protocol, prompts, judge/audit configs, triage rules, table checks, number registry, annotator guide
  scripts/                      cmh_*.py tools (standard library only)
examples/toy/                   synthetic end-to-end example
tests/                          unit and end-to-end tests
```

## Safety and privacy

- A skill runs with your agent's permissions. Read `SKILL.md` and the scripts before you install it.
- The scripts read and write only the files you name. They send nothing anywhere unless you
  configure a model backend: `cmh_judge.py` then calls the endpoint or program in your
  configuration, and nothing else.
- API keys are read from environment variables at run time and are never written to files.
- Full prompts are not stored in the ledger unless you enable it, because they contain corpus text.
- A `command` backend executes the program named in the configuration. Read configuration files
  from other people before running them, as you would read code.
- Do not commit corpora, answer keys, ledgers with corpus text, or keys. `.gitignore` covers common names.
- Sheets for annotators escape cells that spreadsheet programs could execute as formulas.
- The `skills` installer is a third-party tool ([vercel-labs/skills](https://github.com/vercel-labs/skills)).
  It sends anonymous install statistics unless `DISABLE_TELEMETRY=1` is set.

See [SECURITY.md](SECURITY.md) for details and for reporting a vulnerability.

## Disclaimer

This project is provided "as is", without warranty of any kind. It is a methodological aid and does
not guarantee correct results. The authors and contributors are not responsible for how it is used
or for any consequence of its use, including research conclusions, publications, decisions, data
handling, costs of model services, and compliance with laws, licences, terms of service,
data-protection rules or ethics requirements. Users are responsible for their data, their models,
their configurations and their conclusions. Full text: [DISCLAIMER.md](DISCLAIMER.md).

## License

MIT. See [LICENSE](LICENSE).

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md): synthetic data
only, no secrets, tests for every statistical change, English and Chinese docs kept in step.
