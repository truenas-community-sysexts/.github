# Contributing to TrueNAS Community Sysexts

Thanks for taking the time to contribute. These repos build systemd-sysext packages that run on real TrueNAS hosts in real homelabs, and bugs in install scripts, kernel modules, or sysext layouts can leave someone's NAS in a state they have to recover from manually. That shapes most of the guidance below.

These rules are the same for every repo in the org. This file is the single contributing guide: repos do not carry their own `CONTRIBUTING.md` (on GitHub a repo-level file would replace this one, not add to it). Repo-specific build and test details live in each repo's `docs/`.

## How changes flow: your fork > our `dev` > our `main`

Every change reaches a release the same way:

```
your fork (feature branch)  --PR-->  dev  --maintainer sync PR-->  main  -->  builds and releases
```

1. **Fork the repo** and create a branch in your fork from our **`dev`** branch, not `main`.
2. **Open your PR against `dev`.** GitHub pre-selects `main` as the base for PRs from forks, so change the base to `dev` before you submit. A PR from a fork that targets `main` is closed automatically with a note asking you to open it against `dev` instead (it is not retargeted for you, since a fork branch cut from an older `main` could otherwise pull in unrelated history).
3. **CI runs on your PR** (lint, shellcheck, actionlint and the repo's unit tests, depending on the files touched). For a first-time contributor, a maintainer has to approve the workflow run before it starts.
4. **A maintainer reviews and merges it into `dev`.**
5. **Maintainers sync `dev` into `main`** with a pull request, merged as a merge commit so both branches keep a shared history. Contributors never open PRs into `main`.
6. **`main` is what ships.** The scheduled checks and builds run from `main`, and `get.sh` installs the newest release approved for the box's train, built from `main` and only promoted after a hardware-test sign-off (see Hardware testing below).

Automated commits (version tracking, the supported-versions tables, the NVIDIA driver catalog) are made by our CI app directly on `main`; maintainers sync `main` back into `dev` to keep them level.

## Before opening a PR

For anything beyond a typo fix or one-line obvious cleanup, **open an issue or discussion first**. A two-line "I want to do X, here's my plan" message saves everyone time and avoids you sinking effort into a PR that gets closed on direction grounds. PRs that arrive with no context, lots of churn, or no evidence of testing will get closed with a pointer back to this document.

We'd rather have a 10-line conversation than a 500-line cleanup.

## Quality bar for every PR

- **You've read what you're submitting, every line.** If a reviewer asks "why is this here?", "couldn't you do this without the loop?", or "what happens if X is missing?", you can answer.
- **You've tested it.** For non-trivial changes, run a build (`workflow_dispatch` on the relevant build workflow makes this easy; nvidia-driver-support builds on the TrueNAS host instead, see below) and exercise the affected install / uninstall / runtime path on real hardware. If you genuinely can't test something, say so explicitly in the PR description, don't hide it.
- **The diff is scoped to what the PR claims to change.** No drive-by reformatting, no "while I was in there" refactors of untouched code, no new abstractions that don't carry their weight for this specific change.
- **Comments explain *why*, not *what*.** Self-explanatory code shouldn't be narrated. `# Loop through items` above `for item in items:` should be deleted, not committed.
- **No speculative abstractions.** Helper functions used once, parameters added "for future use," base classes with one subclass: strip them.

## AI-assisted contributions

We use AI tools heavily ourselves. A substantial share of the maintainers' commits across these repos are AI-assisted. So contributions written with help from Claude, Copilot, Cursor, ChatGPT, or anything else are welcome on the same terms as any other contribution.

**The bar isn't whether AI wrote it. The bar is whether you can stand behind it.**

You don't have to disclose AI use, but mentioning it in the PR description is helpful: it tells reviewers what kind of review to give. The PR template has an optional slot for this.

What we push back on, regardless of source:

- PRs where the author can't explain why each change is there.
- AI-generated cleanup sweeps that touch unrelated code ("while we're here, let's modernize this loop").
- AI-suggested abstractions, helper functions, or comments that exist only because the model added them.
- Untested changes to install scripts, kernel modules, or anything that runs at boot.

If a reviewer says "this looks AI-generated and you don't seem to know why X is in here", take the feedback seriously. It's not a personal accusation; it's a signal that the PR isn't ready and needs another pass from you, not the model.

## Hardware testing

Most of these repos build sysexts that load kernel drivers or modify boot-time state. "Builds locally" and "CI passes" are necessary but not sufficient for changes that affect the install path, the kernel module, or runtime behavior: those need to be exercised on hardware.

If you don't have access to a repo's target hardware, that's fine, you can still contribute documentation fixes, CI improvements, and discussion. For driver/install changes, either find a way to test or be very explicit in the PR that you couldn't, and what specifically wasn't exercised. Maintainers may hold those PRs until someone can verify on hardware.

### How a build reaches users: per-train sign-off

Every build is published as a **pre-release** and opens hardware-test issues for its TrueNAS trains (25.10, and 27 for every 27.x including RCs; TrueNAS 26 was renamed 27 at its first RC). hailo8-support, coral-pcie-support and memryx-mx3-support build per kernel, so each build gets one issue, for its own train; the other repos open one per supported train. Closing a train's issue as **completed** is the sign-off: it records that build as approved for that train, makes it a full release (whichever train it was tested on), and only then does it install on that train's systems. GitHub's **Latest** is the newest signed-off build on any train. Closing as **not planned** records nothing, so the build never installs on that train (a sign-off on another train still approves it for that other train).

A few consequences worth knowing:

- **A test on one train does not approve the other.** A pass on TrueNAS 27 does not put a build on 25.10 systems, because the kernel, base system and TrueNAS internals differ.
- **Nothing untested installs anywhere**, stable or beta. If nothing is approved for a system's train yet, the installer stops and names the waiting test issue rather than installing something unverified. Releases approved before this scheme count for every train.
- **The installer is gated too.** `get.sh` runs the approved release's own install scripts, not the latest code on `main`, so script changes are hardware-tested like everything else.
- **There is no way to publish straight to users.** The manual "publish to Latest" override was removed on purpose.
- Testing your own branch end to end is still easy: dispatch the build workflow, then install the resulting pre-release with `get.sh --release=TAG`, which pins it and skips the approval check. nvidia-driver-support is the exception: its `build-sysext.yml` is a CI smoke test that publishes nothing, and `release.yml` cuts the releases. Run `scripts/install-nvidia-driver.sh` from a checkout of your branch on the TrueNAS host; it builds the driver there and uses the local scripts and catalog.

[docs/how-releases-work.md](docs/how-releases-work.md) explains the same thing for users, and is the page to point people at when they ask why an install refused.

Test reports are contributions too: if you own target hardware, commenting on a repo's open `hardware-test` issues (`preview-hardware-test` for TrueNAS betas and RCs) with your results is one of the most useful things you can do here, no code required.

## Review process

- All changes go through a PR. `main` and `dev` are protected in every repo: no direct pushes, no force-pushes, no deletion. That applies to maintainers too.
- Only the org owner can override that protection, and only by hand when merging a PR.
- Maintainers may merge their own PRs into `dev` once CI is green and the change is straightforward.
- PRs from non-maintainers will get at least one maintainer review before merge.
- Reviewers may ask you to force-push *your own branch* to clean up history (squash fixup commits, drop drive-by changes) before merging.

## Reporting bugs and requesting features

Use the issue tracker on the repo the bug is in. Include:

- What you ran and what happened.
- What you expected to happen instead.
- TrueNAS version, hardware, and (if relevant) the sysext release tag you have installed.
- Any relevant log output (`dmesg`, `journalctl -u <unit>`, install-script stdout).

For security-sensitive issues, follow whatever `SECURITY.md` says in that repo, or contact a maintainer privately rather than filing a public issue.

## License

By contributing, you agree your contribution is licensed under the same terms as the repo you're contributing to (MIT for all current repos in this org).
