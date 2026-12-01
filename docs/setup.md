# Setup and verification

Clone the public bstack repository to a permanent directory and add its `bin` directory to the PATH your agent uses. Install the companion skills in your own account. The registry runner requires Python and PyYAML.

```sh
git clone https://github.com/broomva/bstack.git
export PATH="$PWD/bstack/bin:$PATH"
bstack skills install
```

From the project checkout, run `bash scripts/setup-project.sh` if your release includes it. This installs the companion skills, replays the registry, and activates the Git hook. If you already have a hook manager, follow the message to chain the project hook.

To verify setup manually, create a work branch and run the checks.

```sh
git switch -c work/first-change
bstack rules check
bstack doctor
```

The registry sends sample tool events to the registered hooks and checks their decisions. A passing force-push proof means the control gate refused that event. No force push is executed. Rows labelled GAP describe rules that still lack an executable proof.

Project scripts resolve from the checkout through `CLAUDE_PROJECT_DIR`. Installed hooks use the `bstack` executable on the harness PATH. If doctor reports an incompatible dispatcher, update that installation and restart the harness with the updated PATH.
