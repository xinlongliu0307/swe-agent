# Contributing

Thanks for helping improve the agent. This page covers setup, the everyday workflow, and how to add
an evaluation task.

## Setup

You need Node 24 or newer, Python 3 and Git. To run the agent you also need a model behind an
OpenAI-compatible endpoint (for example Ollama on `localhost:11434`) or an Anthropic API key.

```
git clone git@github.com:xinlongliu0307/swe-agent.git
cd swe-agent
npm ci
cp .env.example .env
npm run check
```

Edit `.env` for your model. `npm run check` (type check plus unit tests) needs no model and should
pass before you change anything.

For commits, use your GitHub noreply address so no personal email is published:

```
git config user.email "<id>+<username>@users.noreply.github.com"
```

## Workflow

1. Start from an up-to-date `main` and create a branch: `git switch -c <short-topic>`.
2. Make the change, with a unit test in `test/` for any behaviour you add or fix.
3. Run `npm run check`. If the change affects how the agent behaves, also run an eval, for example
   `npm run eval -- --suite v4 --repeat 3 --max-steps 40`, and put the before/after numbers in the
   pull request.
4. Push the branch and open a pull request against `main`. GitHub runs the same checks on it.

Keep the repository neutral: never commit `.env`, API keys, run logs (`runs/`), or anything that
identifies a particular machine, organisation, account or file system path. Use placeholders such
as `<repo>` or `~/projects/...` in examples.

## Adding an eval task

Each task lives in `evals/tasks-vN/<name>/`:

- `repo/`: the starting code, including its existing tests;
- `task.md`: the instruction, written the way a user would ask;
- `check.sh`: exits 0 only when the task is truly solved (hidden checks the agent never sees);
- `test_cmd`: the command that runs the visible tests;
- `solution/`: a reference solution, copied over `repo/` by the validity test.

A new task must fail on the starting code, pass with its solution, and reject plausible partial
fixes. Try a few by hand before you add it. The validity test in `test/eval.test.ts` checks the
first two for every task, so update the expected task count there too. Python task code should run
on Python 3.6 or newer.

## Contributors

- Xinlong Liu ([@xinlongliu0307](https://github.com/xinlongliu0307)), author
- Yuxiao Zhang ([@juanfuooo](https://github.com/juanfuooo)), collaborator
