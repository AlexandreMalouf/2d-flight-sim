# Progress Log

30-day challenge: building a physics-based 2D jet flight simulator in Python
while preparing for an Ordinary Differential Equations course.

## Day 1 — 2026-12-15

**Did:**
- Audited my macOS dev environment: Git 2.46.1 worked; `python`, `pip` and `code` were not found
- Replaced Python 3.13.0rc2 (a pre-release) with stable Python 3.14.11
- Installed the VS Code `code` shell command
- Created the `2d-flight-sim` repo on GitHub (README, Python .gitignore, MIT license) and cloned it
- Wrote and ran my first script, `hello_flight.py` (distance at constant speed)
- Set up GitHub authentication with the GitHub CLI and pushed my first commit

**Learned:**
- PATH is the ordered list of folders the shell searches for commands (`echo $PATH`, `which`)
- Git (local version control) vs GitHub (hosting); the add → commit → push workflow and the staging area
- `--global` vs local Git config; amend a commit only before pushing
- "rc" means release candidate; chose 3.14 over 3.15 for better library support
- f-strings are less error-prone than `+` with `str()`; Python runs the saved file, not the editor contents
- Commit messages: verb + what ("Add …", "Fix …")

**Struggled with:**
- Getting started at all
- Understanding PATH at first
- Push failed: GitHub no longer accepts passwords for Git operations

## Day 2 — 2026-12-16

**Did:**
- Watched ODE lecture 1: order, autonomous vs non-autonomous, parameters, solutions and IVPs, equilibria
- Rewrote `hello_flight.py` as an ODE: dx/dt = v
- Started this progress log

**Learned:**
- dx/dt = v is first-order and autonomous, with v as a parameter; x(t) = vt is its solution
- Equilibria: none when v ≠ 0 (the jet never stops); every position is one when v = 0
- dx/dt = 250t is non-autonomous: the speed grows over time, meaning the jet is accelerating

**Struggled with:**
- Writing an ODE from a known rate of change; my instinct was to start from x(t) instead