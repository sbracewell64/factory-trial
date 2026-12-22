# Help text

A user asks trial or its `greet` command for help and reads the usage line, the description and the arguments on stdout, with exit code 0.

## Sub-features

- `help-root` shows the program usage and lists the `greet` command with `Print a greeting for NAME`.
- `help-greet` shows the `greet` usage, its description `Print a greeting for NAME`, its `name` argument (`who to greet`) and its `--shout` option (`print the greeting in capital letters`).

## How to get to it (user POV)

- Run `python3 -m trial --help` or `python3 -m trial -h`.
- Run `python3 -m trial greet --help` or `python3 -m trial greet -h`.

## Driving it with verify.py

Preconditions:

- Launch printed `RUN=...` and `verify.py doctor --run <RUN>` exits 0.

- **Program help.** Run `verify.py drive --run <RUN> help-root --exit 0 --stdout-has 'usage: trial [-h] command ...' --stdout-has 'Print a greeting for NAME' --stderr '' -- --help`. Stdout starts with `usage: trial [-h] command ...` and has the line `greet     Print a greeting for NAME`. Stderr is empty.
- **Short flag.** Run `verify.py drive --run <RUN> help-root-short --exit 0 --stdout-has 'usage: trial [-h] command ...' --stdout-has 'Print a greeting for NAME' --stderr '' -- -h`. Stdout matches `help-root`, and stderr is empty.
- **Command help.** Run `verify.py drive --run <RUN> help-greet --exit 0 --stdout-has 'usage: trial greet [-h] [--shout] name' --stdout-has 'Print a greeting for NAME' --stdout-has 'who to greet' --stdout-has 'print the greeting in capital letters' --stderr '' -- greet --help`. Stdout starts with `usage: trial greet [-h] [--shout] name`, then the description `Print a greeting for NAME`, and has `name        who to greet` and `--shout     print the greeting in capital letters`. Stderr is empty.
- **Command short flag.** Run `verify.py drive --run <RUN> help-greet-short --exit 0 --stdout-has 'usage: trial greet [-h] [--shout] name' --stdout-has 'Print a greeting for NAME' --stdout-has 'who to greet' --stdout-has 'print the greeting in capital letters' --stderr '' -- greet -h`. Stdout matches `help-greet`, and stderr is empty.

## Gotchas

- Help goes to stdout with exit 0 and leaves stderr empty. Usage errors go to stderr with exit 2. Keep `--stderr ''` in every recipe here. It is the only assertion that proves help wrote nothing to stderr.
- argparse wraps and aligns help text by terminal width and Python version. Assert the key lines with `--stdout-has`; do not assert the whole help text with `--stdout`.
- The unit test `test_help_describes_greet` checks that `--help` and `greet --help` print `Print a greeting for NAME` and no longer print `Say hello`. The unit test `test_greet_help_lists_shout` checks that `greet --help` names `--shout`. Neither checks `-h` or the usage lines; this recipe does.
