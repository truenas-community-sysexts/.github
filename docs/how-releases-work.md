# How releases work: which build your system gets

Every sysext in this org installs with the same one-liner shape:

```bash
curl -fsSL https://raw.githubusercontent.com/truenas-community-sysexts/<repo>/main/get.sh | sudo bash
```

`get.sh` works out which build suits your system, checks it, and runs that build's own installer. This page explains how it chooses, why it sometimes refuses, and how you can help.

## The short version

- A build is only installed after somebody has run it on real hardware and said it worked.
- "Worked" is recorded per TrueNAS train, so a pass on TrueNAS 27 does not put that build on 25.10 systems.
- If nothing has been signed off for your system yet, the installer stops and tells you what it is waiting for. It does not install something untested.

## Trains

A "train" is a TrueNAS release line:

- **25.10**, **25.04**: the version's first two parts.
- **27**: from TrueNAS 26 onward the major version alone is the train, so every 27.x release, RCs included, is train 27. TrueNAS 26 was renamed 27 at its first release candidate (27.0.0-RC.1), so 27 is a new train: sign-offs from the 26 betas do not carry over to it.

Trains matter because TrueNAS changes between them in ways that affect these packages: different kernels, different system libraries, and different internal APIs that the install scripts use.

## What get.sh does

1. Reads your TrueNAS version and works out your train.
2. For driver sysexts (coral, hailo, memryx), also reads your running kernel (`uname -r`). A kernel module only loads on the exact kernel it was built for, so this is the first filter.
3. Finds published releases approved for your train, and takes the newest.
4. Runs **that release's own installer**, not the newest code in the repo. So the installer you run is the one that was tested. Most releases carry a prebuilt image, which is checked against the release's checksum. nvidia-driver-support releases carry none: NVIDIA's license bars redistributing the driver, so its installer builds the image on your system.
5. Sets up persistence, so the sysext survives reboots and TrueNAS updates.

To install one exact build instead, pin it. This skips the approval check and is how a tester installs a build under test:

```bash
curl -fsSL .../main/get.sh | sudo bash -s -- --release=TAG
```

## What "approved" means

Every new build is published as a **pre-release** and opens a hardware-test issue for each train it targets. Closing that issue as completed is the sign-off, and it records approval for that build's train in the release notes, as a line like:

```
<!-- verified-train: 27 -->
```

So:

- A sign-off on TrueNAS 27 makes that build available to 27 systems. 25.10 systems keep whatever was last approved for 25.10.
- A signed-off build becomes a full release, whether it was tested on a stable train or a preview (beta/RC) one. A stable system still never installs a preview build.
- GitHub's **Latest** badge marks the newest signed-off build on any train. The installers never select by it; they pick the newest build approved for your train.
- Builds that were promoted before this scheme started count for every train. Nothing that used to install stopped installing.
- A build rejected during testing (its issue closed as "not planned") is never installed on that train. Where a build has one issue per train, a pass on another train still releases it for that other train.

## When nothing is approved yet

You will see a message naming your train and the builds that are waiting, with links to their test issues. Nothing is installed. This normally means a build exists but nobody with your hardware has tested it yet.

Your options:

- Wait for someone to sign it off.
- Test it yourself and sign it off (see below).
- Pin the untested build deliberately with `--release=TAG`, accepting the risk.

## Helping: testing takes about ten minutes

This is the most useful thing a user can do here, and it needs no coding.

Each waiting build has an issue whose title says what to test, on what hardware, and on which TrueNAS version, for example:

```
Hardware test: Coral TPU driver Gasket 1.0-18.4 | TrueNAS 25.10.7 (kernel 6.12.105) | k6.12.105-gasket1.0-18.4-r14
```

The issue body is a step-by-step procedure: pre-checks, install, verify, reboot and re-verify, each with the exact commands and the output to expect. Run it, comment with what you saw, and close the issue as completed if it worked. That single act is what releases the build to everyone else on your train.

If it did not work, comment with the details and close it as "not planned" instead. That is just as useful: it keeps a broken build away from other people's systems on your train.

## Uninstalling

```bash
curl -fsSL .../main/get.sh | sudo bash -s -- --uninstall
```

This uses the same approved release's uninstall scripts, so the removal matches the install.

## For maintainers and contributors

See [CONTRIBUTING.md](../CONTRIBUTING.md) for the contribution flow and the sign-off rules from the maintainer side.
