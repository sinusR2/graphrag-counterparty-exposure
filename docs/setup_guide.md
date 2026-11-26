# Setup Guide

Full walkthrough for getting a working development environment, with the reasoning behind
each step. The README has the short version; this is the one to read if something does not
work or if you want to know why a step exists.

Commands are given for Windows PowerShell, with the macOS/Linux equivalent noted where it
differs. Where the Linux route differs a lot (Python version, PyTorch, VS Code, GitHub
login), it has its own block, marked **Linux**. Run the commands in a terminal; once you
have cloned the repository, stay in its root folder.

---

## 1. Prerequisites

- **Python 3.12.** This is the version the project is developed and tested on.
  `pyproject.toml` declares `>=3.12`, but `sentence-transformers` and `torch` tend to lag
  a few months behind the newest Python release, so a much newer interpreter may fail at
  install time. Check with `python --version`. On current Ubuntu/Kubuntu the system Python
  is newer than 3.12; see the Linux block below.
- **Git.**
- **A free Neo4j AuraDB instance.** Sign up at
  [neo4j.com/product/auradb](https://neo4j.com/product/auradb/), create a free instance,
  and save the connection URI, username and generated password immediately — the password
  is shown once and cannot be retrieved afterwards.
- **An Anthropic API key** from the [Claude Console](https://platform.claude.com). This
  is billed pay-as-you-go and is separate from any Claude subscription. Setting a spend
  limit is advisable.
- **A Companies House REST API key.** Register at the
  [developer hub](https://developer.company-information.service.gov.uk/), create an
  application, and generate an API key client. The application must be **Live**, not
  Test/Sandbox — the sandbox serves only the filing APIs and returns nothing useful for
  reading the public register.

No key is needed for GLEIF; that API is open.

### Windows only — PowerShell execution policy

Windows blocks PowerShell from running local scripts by default, including the virtual
environment's own activation script. If `.venv\Scripts\Activate.ps1` fails with
`PSSecurityException` / `UnauthorizedAccess`, run this once in a normal (non-admin)
PowerShell window:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

`RemoteSigned` permits locally-created scripts while still requiring anything downloaded
from the internet to be signed. This is the standard developer setting, not a security
downgrade.

### Linux only — Python 3.12 via uv

Ubuntu and Kubuntu 26.04 ship Python 3.14 as the system Python and publish no `python3.12`
package. The system Python must not be replaced: parts of the desktop depend on it.
`uv` solves this. It is a Python installer and environment tool from Astral (the company
behind Ruff, which this project already uses) that downloads further Python versions into
your home directory and leaves the system Python alone.

`uv` is not in the Ubuntu repositories (`apt search uv` only finds unrelated packages), so
install it with Astral's installer:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

This downloads a shell script from Astral's website and runs it, so you are trusting the
publisher, as with any installer you run. Close the terminal and open a new one afterwards
so the new `uv` command is found, then check:

```bash
uv --version
```

Alternatives, not used here: `pipx install uv` (works, but you first need `pipx` itself,
and you get the same program), the deadsnakes PPA (third-party packages installed with
root rights and tied to each Ubuntu release), or building Python 3.12 from source (slow,
and you maintain it yourself).

`uv` downloads Python 3.12 automatically the first time you create a virtual environment
with it (section 2). To fetch it in advance: `uv python install 3.12`.

### Phase 6 only — Tesseract

The scanned-document step needs the OCR program Tesseract. On Linux:
`sudo apt install tesseract-ocr`. Nothing earlier needs it.

---

## 2. Clone and install

### GitHub access over SSH (Linux; needed on any new machine that will push)

Cloning a public repository over HTTPS works without any login, but pushing needs one. An
SSH key is the usual way and avoids typing a password at each push.

1. Tell git who you are. The e-mail is GitHub's private "noreply" address (GitHub →
   Settings → Emails shows it), so your real address does not end up in commits:

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "<id>+<username>@users.noreply.github.com"
   ```

2. Create a key pair. Accept the default file path, give the key a passphrase, and use the
   machine's name as the comment so you can tell your keys apart on GitHub:

   ```bash
   ssh-keygen -t ed25519 -C "<machine-name>"
   ```

   It prints a "fingerprint" (a short checksum of the public key) and a "randomart image"
   (the same checksum drawn as a picture). Both are for visual comparison only; they are
   not secrets and there is nothing to save. The trailing `<machine-name>` is only a label.

3. Let the SSH agent remember the unlocked key, so the passphrase is asked once per login
   session and not at every push. Create or edit `~/.ssh/config`:

   ```
   Host github.com
       AddKeysToAgent yes
   ```

   then `chmod 600 ~/.ssh/config` (ssh ignores a config file other users could write to).
   `echo $SSH_AUTH_SOCK` should print a path; empty output means no agent is running.

4. Show the public key and add it on GitHub (Settings → SSH and GPG keys → New SSH key,
   type **Authentication Key**):

   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

   Only ever upload the `.pub` file's content. The file without `.pub` is the private key
   and must never leave the machine.

5. Test it:

   ```bash
   ssh -T git@github.com
   ```

   On the first connection ssh asks whether to trust GitHub's host key. Compare the
   fingerprint it shows with the ED25519 fingerprint GitHub publishes in its documentation
   ("GitHub's SSH key fingerprints"), then answer `yes`. Success looks like
   `Hi <username>! You've successfully authenticated, but GitHub does not provide shell
   access.` On KDE the first connection can fail instead; see Troubleshooting.

Once per machine, also set git to refuse silent merges when pulling (explained in section 8):

```bash
git config --global pull.ff only
```

### Windows

```powershell
git clone https://github.com/sinusR2/graphrag-counterparty-exposure.git
cd graphrag-counterparty-exposure
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

### Linux

```bash
git clone git@github.com:sinusR2/graphrag-counterparty-exposure.git
cd graphrag-counterparty-exposure
uv venv --python 3.12 --seed .venv
source .venv/bin/activate
which python
python --version
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -e ".[dev]"
```

Notes on the Linux block:

- `--seed` puts `pip` into the new environment. Without it, `uv` creates an environment
  with no `pip`, and the `pip install` commands below fail or reach a different `pip`.
- `which python` must print a path inside the project's `.venv`, and `python --version`
  must say 3.12.x.
- **CPU PyTorch first, and why.** `sentence-transformers` depends on `torch`. On Linux, the
  default `torch` package from PyPI is built for NVIDIA graphics cards and pulls in several
  gigabytes of CUDA libraries, which are useless on a machine without a supported NVIDIA
  GPU. Installing the CPU-only build first (from PyTorch's own CPU index) makes pip see the
  requirement as already satisfied. Check afterwards: `pip list | grep -i -E
  'torch|nvidia|numpy'` shows `torch ...+cpu` and no `nvidia-` packages, and
  `python -c "import torch; print(torch.cuda.is_available())"` prints `False`. A warning
  about NumPy printed while installing torch is harmless; NumPy arrives with the project
  install. On Windows the default PyPI build is already CPU-only, so this step is Linux-only.
- The project install (`pip install -e ".[dev]"`) does not download torch again, because the
  CPU build already satisfies the requirement.

### All systems

Confirm the environment is active before installing anything — the prompt should show
`(.venv)`, and:

```powershell
Get-Command python                  # macOS/Linux: which python
```

should resolve to a path inside the project's `.venv`, not to a global install. This is
also the check to run whenever the editor appears to have "lost" your packages.

**About the install command.** `.` installs from `pyproject.toml` in the current
directory; `[dev]` additionally installs the optional development group (pytest, Ruff,
pre-commit, ipykernel). `-e` installs in editable mode, so the installed package is a live
link back to `src/` rather than a frozen copy — useful while developing, irrelevant if you
are only running the code. A plain `pip install .` gives working imports too, just without
live editing, and is the right choice for a container image that does not need dev tooling.

pip may print a notice that a newer version of pip is available. It is safe to upgrade
with `python -m pip install --upgrade pip`. Going through `python -m` avoids Windows
locking pip's own executable while it replaces itself.

---

## 3. Configuration

Copy the template and fill in real values:

```powershell
Copy-Item .env.example .env         # macOS/Linux: cp .env.example .env
```

`.env` is gitignored and must never be committed. `.env.example` is committed and must
never contain real values.

Configuration is read in `src/graphrag_exposure/config.py` via `python-dotenv`.
`load_dotenv()` looks for a file named `.env` starting in the current directory and walking
upward, reads each `KEY=value` line, and injects the result into `os.environ`.

Values are then read with square-bracket access (`os.environ["..."]`) rather than `.get()`,
deliberately: a missing variable raises a `KeyError` naming exactly which one is absent,
at import time, rather than returning `None` and failing confusingly later inside a
database connection attempt.

Keep every line in `.env` as bare `KEY=value`, and put comments on their own line.
`.env` parsing is not standardised: some tools treat a trailing `# comment` or
surrounding quotes as part of the value, and a mis-parsed value usually surfaces far from
where it was set, such as a failed database or API authentication.

---

## 4. Pre-commit hooks

```powershell
pre-commit install
```

`pre-commit` is already installed as part of the dev dependency group; this command
activates the git hooks defined in `.pre-commit-config.yaml`. They then run automatically
on every commit:

- **Ruff** — linting with auto-fix, and formatting.
- **trailing-whitespace / end-of-file-fixer** — trivial hygiene.
- **check-added-large-files** — blocks accidentally committing a large data dump.
- **nbstripout** — strips notebook output cells before commit. Without it, re-running a
  notebook changes its stored outputs even when the code has not changed, producing noisy
  diffs, and raw API responses sitting in outputs are exactly what trips the large-file
  check.

If a hook reports `Failed` and says it modified files, nothing is broken: see
Troubleshooting below.

Pinned hook versions go stale. `pre-commit autoupdate` updates them all; review the diff
before committing it, as with any dependency bump.

---

## 5. Editor setup

The repository ships `.vscode/settings.json`, `extensions.json` and `launch.json`. None
contain machine-specific paths or secrets, which is what makes the project clone-and-go.

Opening the folder in VS Code prompts you to install the recommended extensions. The
settings enable pytest in the Testing sidebar, auto-activate the virtual environment in new
terminals, and run Ruff's formatting, auto-fixable lint rules and import sorting on save.
Everything Ruff changes on save is style only — never program logic — and every change is
visible in `git diff` before you commit.

`launch.json` provides two debugger configurations, available from the Run and Debug panel
(F5):

- **FastAPI: uvicorn** — starts the API with the debugger attached, so a misbehaving
  endpoint can be stepped through rather than reasoned about from log output.
- **Pytest: current file** — runs the open test file with the debugger attached.

If VS Code appears to be using the wrong interpreter, fix it via
`Ctrl+Shift+P` → `Python: Select Interpreter`. For notebooks, choose the `.venv` through
*Select Kernel* → *Python Environments*.

**Windows-only items.** The PowerShell extension in `extensions.json` and any setting that
makes PowerShell the terminal shell apply to Windows only. On Linux, ignore a prompt to
install the PowerShell extension; the default shell (bash) is what the Linux commands in
this guide assume.

### VS Code on Linux

Install Microsoft's `.deb` package from [code.visualstudio.com](https://code.visualstudio.com/),
not the Snap version (Snap's sandbox interferes with terminals and extensions).

Installing the `.deb` by double-clicking it (which opens Discover) skips the step that adds
Microsoft's package repository. `apt policy code` then shows only the installed version and
no repository, so VS Code would never update itself through the normal system updates. To
add the repository, follow the Linux page of the VS Code documentation
(`https://code.visualstudio.com/docs/setup/linux`). Two parts are involved: the signing key,
which is `/usr/share/keyrings/microsoft.gpg` (it already existed after installing the
`.deb`; if it does not exist on your system, create it with the commands on that page), and
the repository definition `/etc/apt/sources.list.d/vscode.sources`. Create the definition
with one single-line command, not by pasting a multi-line block:

```bash
printf '%s\n' 'Types: deb' 'URIs: https://packages.microsoft.com/repos/code' 'Suites: stable' 'Components: main' 'Architectures: amd64,arm64,armhf' 'Signed-By: /usr/share/keyrings/microsoft.gpg' | sudo tee /etc/apt/sources.list.d/vscode.sources > /dev/null
```

Why single-line: this file uses the "deb822" format, in which an empty line ends an entry.
Pasting the block in a terminal or chat window can insert an empty line after every line;
the file then contains six one-line entries, and `apt` stops with `Malformed entry 1 in
sources file ... (URI)` and refuses every command, not only VS Code's, until the file is
fixed. Check the file with `cat -A /etc/apt/sources.list.d/vscode.sources` (six lines, no
empty ones; `$` marks each line end), then run `sudo apt update` and `apt policy code`. The
Microsoft repository must now appear next to the installed version.

### VS Code user settings

The repository's `.vscode/settings.json` covers the project. Your own preferences live in
**User Settings**, which are not part of the repository, so a new machine starts without
them unless Settings Sync is used. The file is `%APPDATA%\Code\User\settings.json` on
Windows and `~/.config/Code/User/settings.json` on Linux; the quickest way to it is
`Ctrl+Shift+P` → `Preferences: Open User Settings (JSON)`.

Settings worth setting by hand on a new machine:

```json
{
  "files.autoSave": "afterDelay",
  "python.terminal.useEnvFile": true,
  "editor.guides.bracketPairs": "active",
  "notebook.lineNumbers": "on",
  "gitlens.ai.enabled": false
}
```

Only if the Claude Code extension is installed: `"claudeCode.preferredLocation": "panel"`
and `"claudeCode.initialPermissionMode": "manual"`.

Do not copy a whole settings file between operating systems. It holds Windows paths
(`python.defaultInterpreterPath`), Windows-only terminal and PowerShell entries and
extension leftovers that mean nothing on Linux; add single settings on purpose.

Note on auto-save and Ruff: the Ruff on-save actions in `.vscode/settings.json` are set to
`"explicit"`, which means only a manual save (`Ctrl+S`) runs them. With auto-save on, files
are saved without them. Nothing is lost: the pre-commit hooks run the same Ruff checks at
every commit.

---

## 6. Project layout

```
src/graphrag_exposure/
├── config.py             # loads .env, central settings
├── logging_config.py     # logging setup
├── ontology/             # ontology artefacts
├── ingestion/            # GLEIF and Companies House data pull + parsing
├── entity_resolution/    # tiered matching cascade
├── retrieval/            # graph-traverse-first retrieval loop
└── api/main.py           # FastAPI entrypoint

tests/                    # mirrors the src/ structure
notebooks/                # exploratory work — never imported by real code
scripts/                  # one-off utilities
docs/                     # this file, plus design_decisions.md
data/raw/, data/processed/ # gitignored; never committed
```

A `src/` layout is used deliberately: it prevents accidentally importing the package from
the working directory instead of the installed one, which means tests run against the
package as an installed user would encounter it.

### Logging

`configure_logging()` is called once at program start — the top of `api/main.py`, and in
any standalone script. Every other module gets a module-scoped logger:

```python
import logging
logger = logging.getLogger(__name__)
```

Use `.info()` for major pipeline steps, `.warning()` for expected but notable fallbacks
(an entity dropping to manual review), and `.error()` or `logger.exception()` inside an
`except` block for real failures. Console output only — there is no log file or logging
service, and none is needed.

---

## 7. Verification

- [ ] A new integrated terminal shows `(.venv)` automatically
- [ ] `Get-Command python` (Linux: `which python`) resolves inside `.venv`
- [ ] Saving a `.py` file with deliberately messy import order auto-fixes on save
      (manual `Ctrl+S`, see the auto-save note in section 5)
- [ ] `pytest` runs from the Testing sidebar and discovers `tests/`; while `tests/` holds
      no tests yet, "no tests collected" is the correct result
- [ ] Plain `git status` does not list `.venv/`, `.env` or `data/raw/*` at all.
      `git status --ignored` lists them under "Ignored files". "Ignored" means exactly this:
      git does not track them and does not offer them for staging.
- [ ] `ruff check .` ends with "All checks passed!"
- [ ] `python scripts/screen_candidates.py "Centrica"` runs to the end without a line
      starting with `!` (needs the Companies House key in `.env` and internet access). This
      is the end-to-end check that Python version, packages, `.env` and network access all
      work. Reference result: CENTRICA PLC, LEI `E26EDV109X6EEPBKVH76`, 28 ultimate
      children, 24 Companies House descendants, 7 lapsed, 23 nodes in Step 2, maximum
      Companies House depth 2, 6 nodes at depth 2 or more. Live registers change, so small
      deviations over time are possible; large ones are not expected.

---

## 8. Working on the project

**Changing dependencies.** Edit `pyproject.toml`, re-run `pip install -e ".[dev]"`, commit
the change. Note that this installs additions but does not remove anything you deleted from
the file — use `pip uninstall` explicitly for that. At the end of each phase it is worth
deleting `.venv` and rebuilding it from `pyproject.toml` alone; this is the real test that
the file is complete, and it catches anything that only worked because it was once
installed manually and never declared. On Linux, rebuild with the CPU PyTorch step from
section 2 included.

**Branching.** One branch per phase, named after the phase (`phase1-data-reconnaissance`,
`phase2-entity-selection`). Tooling and housekeeping changes go straight to `main`;
anything that does a phase's actual work goes on its branch. Push the branch as soon as it
exists:

```powershell
git switch -c phase1-data-reconnaissance
git push -u origin phase1-data-reconnaissance
```

**The routine that keeps the work from living on one machine only.** Pushing once is not
enough; a branch that was pushed at its creation and never again exists on GitHub only as
an old snapshot. Make these two moments habits:

- **Start of every working session:** `git pull`. It brings in whatever was pushed from the
  other machine. (If the repository was cloned before the branch existed on GitHub, run
  `git fetch --prune origin` first, so the local list of remote branches is current.)
- **End of every working session:** `git status` (nothing important uncommitted), commit,
  then `git push`.

To check the result, `git branch -vv` lists each local branch with the remote branch it
follows. `[ahead 2]` after a branch means two commits exist only on this machine; nothing
after the name means it is level with GitHub. A push that reports `Total 0` uploaded
nothing new: the commits were already on GitHub.

Once per machine, run `git config --global pull.ff only`. It is a stored setting (kept in
`~/.gitconfig`), not a command to repeat. It makes `git pull` refuse to create an automatic
merge commit when your branch and GitHub's have both moved on, and report the situation
instead. That is the right default for one person on two machines: if the refusal happens,
you have forgotten a push on one of them, and you want to look at it, not have git
silently paper over it.

Before the first push of a new branch, check that no secret is tracked:
`git ls-files | grep -E 'env|key'` (PowerShell: `git ls-files | Select-String 'env|key'`)
must show only `.env.example`.

A phase is ready to merge when the exit criterion defined for it is met, not when it feels
polished. Merge with an explicit merge commit so the phase shows up as one unit in the
history, then tag the milestone and delete the branch. Push `main` and the tags **before**
deleting the branch on GitHub, so the work is on GitHub in its final place first:

```powershell
git switch main
git merge --no-ff -m "Merge phase 1: data reconnaissance" phase1-data-reconnaissance
git tag -a phase1-complete -m "Phase 1: data reconnaissance complete"
git push origin main --tags
git branch -d phase1-data-reconnaissance
git push origin --delete phase1-data-reconnaissance
```

Pass the merge message with `-m`. Without it, git opens an editor for the message — Vim by
default on Windows — and the generated default is almost always what you want anyway.

**Notebooks** live in a flat `notebooks/` folder, prefixed with the phase they belong to
(`phase2_candidate_screening.ipynb`). Outputs are stripped automatically on commit by
`nbstripout`.

**Commit messages** follow Conventional Commits — `<type>: <description>`, where `feat` is
a new feature, `fix` a bug fix, `docs` a documentation-only change, and `chore` routine
tooling or setup work with no application logic.

---

## 9. Troubleshooting

**`warning: in the working copy of 'X', CRLF will be replaced by LF`** — expected on
Windows, and the `.gitattributes` line-ending normalisation working correctly. It can
reappear for any new file the first time it is staged, and is safe to ignore every time.

**`git status` collapses new folders into a single line** — git's shorthand for a directory
in which nothing has ever been tracked. `git status -u` expands it. This looks alarming for
`data/`, where `.gitignore` excludes the contents but un-ignores two `.gitkeep` files; the
rule is applied correctly underneath, and `git add .` stages only the `.gitkeep` files.

**A commit is rejected and a hook says `Failed` / `files were modified by this hook`** —
the hook fixed something (typically a missing newline at the end of a file) and stopped the
commit on purpose, so that the commit never contains changes you have not seen. Run
`git add` on the modified files and commit again; the second run passes. If the hook
reports a problem it cannot fix itself, such as a Ruff lint error, edit the code, stage it,
and retry. `git commit --no-verify` skips every hook and should not become a habit.

On Windows the same situation can instead appear as `Stashed changes conflicted with hook
auto-fixes... Rolling back fixes`. It means unstaged changes existed at commit time —
typically the hook's own fix from the previous attempt. Nothing is lost. Stage the modified
files and commit again; retrying without staging repeats the conflict indefinitely.

**VS Code underlines an import as unresolved right after installing a package** — the
language server indexes installed packages when the interpreter is selected and can lag
behind a large install. If the code runs, only the editor is stale: use
`Ctrl+Shift+P` → `Python: Restart Language Server`, or `Developer: Reload Window` if that
does not clear it. The same reload fixes a freshly created `.venv` that is missing from the
notebook kernel list.

**VS Code notification: "An environment file is configured but terminal environment
injection is disabled."** — this asks whether VS Code should also inject `.env` values into
the integrated terminal's shell environment, which is separate from `load_dotenv()` reading
them inside Python. There is no working "don't show again", so the pragmatic fix is to add
`"python.terminal.useEnvFile": true` to your personal User Settings rather than to this
repository's workspace settings.

**`git status` shows `.vscode/settings.json` as modified after using `Python: Configure
Tests`** — that command rewrites the tracked settings file. It adds
`"python.testing.unittestEnabled": false` and removes the file's final newline. Do not run
it: pytest is already enabled in the committed settings. If it happened, look at the change
with `git diff .vscode/settings.json` and undo it with `git restore .vscode/settings.json`.
Do not commit it.

**The Testing sidebar shows only a folder name, and `pytest` says "no tests collected"** —
correct while `tests/` contains no test files yet. Nothing to fix.

**The first `pip install` on Linux downloads several gigabytes** — the default PyTorch build
with NVIDIA CUDA libraries was selected. Stop it, and install the CPU build first, as in
section 2. If it was already installed, `pip uninstall torch` and remove the `nvidia-*`
packages (`pip list | grep nvidia`), then run the CPU install.

**`git push` fails with an authentication or "Permission denied (publickey)" error on
Linux** — no SSH key is registered with GitHub for this machine, or the remote uses an
HTTPS URL. Check the remote with `git remote -v`: it should start with `git@github.com:`.
Set up the key as in section 2; to change the remote, `git remote set-url origin
git@github.com:sinusR2/graphrag-counterparty-exposure.git`.

**`ksshaskpass: Unable to parse phrase ... Are you sure you want to continue connecting`
on the first SSH connection (KDE)** — ssh asks you to confirm GitHub's host key, and KDE's
password helper (`ksshaskpass`) tries to answer that yes/no question and cannot. Run
`SSH_ASKPASS_REQUIRE=never ssh -T git@github.com` instead. This makes ssh ask in the
terminal; compare the fingerprint with GitHub's published ED25519 fingerprint, answer
`yes`, and the question never comes up again for this machine.

**`apt` fails with `Malformed entry 1 in sources file vscode.sources (URI)`** — see
"VS Code on Linux" in section 5: the file contains empty lines.
