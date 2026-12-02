# Setup and verification

Clone the public bstack repository to a permanent directory and add its `bin` directory to the PATH your agent uses. Install the companion skills in your own account. Skill installation requires Node.js and npx. The registry runner requires Python and PyYAML.

```sh
python3 -m venv "$HOME/.venvs/bstack"
"$HOME/.venvs/bstack/bin/python" -m pip install PyYAML
git clone https://github.com/broomva/bstack.git
export PATH="$PWD/bstack/bin:$HOME/.venvs/bstack/bin:$PATH"
bstack skills install
```

From the project checkout, run `bash scripts/setup-project.sh` if your release includes it. This installs the companion skills, replays the registry, and activates the Git hook. If you already have a hook manager, follow the message to chain the project hook.

For releases without the setup script, inspect the existing hook configuration with `git config --show-origin --get core.hooksPath` and the active hooks directory with `git rev-parse --git-path hooks`. On a fresh clone with no configured hook manager or executable custom hooks, run `git config --local core.hooksPath .githooks`. Otherwise, have your existing pre-commit hook invoke `.githooks/pre-commit` and propagate its exit status. Older versions look for the bstack checkout in fixed locations, including `$HOME/broomva/bstack`. If a commit prints “skipping rate check”, use that checkout location or upgrade the project hook.

To verify setup manually, create a work branch and run the checks.

```sh
git switch -c work/first-change
bstack rules check
bstack doctor
```

The registry sends sample tool events to the registered hooks and checks their decisions. A passing force-push proof means the control gate refused that event. No force push is executed. Rows labelled GAP describe rules that still lack an executable proof.

Project scripts resolve from the checkout through `CLAUDE_PROJECT_DIR`. Installed hooks use the `bstack` executable on the harness PATH. If doctor reports an incompatible dispatcher, update that installation and restart the harness with the updated PATH.
