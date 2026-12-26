# Textual scope gates and executor egress in ARTEX-CC: a responsible disclosure write-up

*By Punya Malaiya Jain*

On 13 December 2026 I privately reported how the textual engagement-scope checks on ARTEX-CC's `capture_command_output` MCP tool behave for commands that name no host and for commands that build an address at run time. The ARTEX-CC maintainers reproduced all three of my observations. They classified the runtime-address behaviour as a documented limitation of the textual gate, with executor egress (`ARTEX_EXEC_EGRESS=scope`) as the control that confines traffic. They agreed that a side note in my report, about dotted local file names being read as hosts, was a real correctness bug, and fixed it in the open. That fix shipped in v0.14.2 with credit to me.

This post describes what I tested, what held, and what the maintainers concluded. It is deliberately narrow. I did not test executor egress, and I do not claim that it can be bypassed.

## Summary

- **What I looked at:** the textual scope gates on `capture_command_output`, at commit `87618cac3c`. These are the first-pass host and IP extraction in the tool, and `api.CaptureGate` / `checkCommand`.
- **What held:** a command that literally named an out-of-scope host (`echo out-of-scope.example.test`) was refused.
- **What the textual gates allowed:** a hostless local write, and a command that built an IPv4 address at run time with `printf` and only echoed it.
- **What I did not test:** executor egress. The iptables egress chain defaults to off outside Docker, and I did not enable it.
- **Maintainers' conclusion:** the behaviour I described holds on `87618cac`, v0.14.0 and v0.14.1. The runtime-address case is a limitation of the textual gate that they had already documented and disclosed, so there is no new advisory for it.
- **The dotted-path bug:** a local path whose basename contains a dot, such as `outside-marker.txt`, could be parsed as a domain. This made the tool refuse legitimate commands. It was fixed in [PR #713](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/713), shipped in v0.14.2, and credited to Punya Malaiya Jain.
- **Disclosure:** the maintainers lifted the embargo on 20 December 2026, after [GHSA-hgvf-gp6m-wrx3](https://github.com/SREsAreHumanToo/ARTEX-CC/security/advisories/GHSA-hgvf-gp6m-wrx3) was published.

## Background

ARTEX-CC is an open-source project ([SREsAreHumanToo/ARTEX-CC](https://github.com/SREsAreHumanToo/ARTEX-CC)). Its `capture_command_output` tool runs a command and captures the output for an engagement. Before a command runs, the tool checks it against the engagement scope.

As the maintainers described it in their assessment, that check has two passes:

1. `extractTargets` (`tools/evidence_tools.go`) picks out IPv4 and domain-shaped strings anywhere in the command and checks each against the engagement scope.
2. `api.CaptureGate` runs `checkCommand` (`api/intercept_enforce.go`), the same shell-aware gate the chat Bash tool uses.

Both passes read the text of the command. Separately, executor egress (`ARTEX_EXEC_EGRESS=scope`) is an iptables chain that confines where commands can connect. The project's documentation describes the shell scope hook as a best-effort check of the targets a command names, and points to executor egress as the control that confines traffic when a program works out a host for itself.

## What I tested

I tested offline. I did not start the full server or PostgreSQL. I exercised the tool function and `CaptureGate` in a no-network bubblewrap sandbox, with a scope store that denies every named target. Every command was a harmless marker-file or echo test.

I reported three observations:

1. **A hostless local write.** A `touch` of a marker file whose name contains no dots ran both with no gate and with the production `CaptureGate` wired in. The first-pass extractor returned no targets, so the scope store was never consulted, and `CaptureGate` also saw zero targets and allowed the command.
2. **A literal out-of-scope host.** In the same setup, `echo out-of-scope.example.test` was blocked.
3. **An address built at run time.** A command that built an IPv4 address at run time with `printf` and only echoed it was allowed by the textual gates, because no IP or domain literal appeared in the text they inspect.

I also noted a side issue: a local path whose basename contains a dot, for example `outside-marker.txt`, can be parsed as a domain by the first-pass extractor, so a hostless file operation may be misclassified as targeting a host.

In the report I was explicit about the boundary of the finding. It was not a claim that executor egress can be bypassed. I did not enable or test the iptables egress chain. I rated it Medium in my own assessment, limited to the textual gates and only relevant when executor egress is off.

I suggested three changes:

- Treat commands with no extracted targets as needing an explicit workspace or allow-list bound, rather than an implicit allow.
- When `capture_command_output` is registered, require `ARTEX_EXEC_EGRESS=scope`, or refuse to register the tool, or warn and disable it, so that default-off egress outside Docker does not leave only the textual gates in force.
- Tighten the first-pass extractor so dotted local paths are not treated as domains.

I said I would follow the project's 90-day disclosure window and would not publish without coordinating with the maintainers. I also offered to share the offline test harness privately.

## The maintainers' response

The maintainers acknowledged the report early on 14 December (IST) and said they had reproduced the behaviour on `87618cac` and on their current main branch. On 20 December they sent a full assessment.

### What they reproduced

They confirmed all three observations, on `87618cac` and also on v0.14.0 and v0.14.1, which had been released since my report. For the runtime-address case they used a command that builds the address with `printf` and echoes it: `H=$(printf '%d.%d.%d.%d' 198 51 100 7); echo $H`.

They also went one step further than my report. Because my example only printed the address, they tried commands in which a program assembles an address itself and then connects to it. In those cases the textual gates did not see the address and the connection went through. Their examples were interpreter one-liners and a workspace script that computes its own target. They noted that since v0.14.0 the gates do refuse literal addresses in any form, including integer and hex IPv4, `/dev/tcp` paths, and literals inside interpreter code or scripts a command runs, as well as scripts piped into a shell that the gate cannot read. Their summary was that no check of shell text can follow what an arbitrary program computes, and that this is the job of executor egress.

### Why they treat it as a documented limitation

The maintainers pointed to their documentation, which says the shell scope hook "cannot follow what a program computes at run time, and `ARTEX_EXEC_EGRESS=scope` is the control that confines traffic", and that egress is off outside Docker unless it is set ([executor egress docs](https://artex-cc.com/docs/web-ui/#executor-egress)). They also pointed to earlier published advisories, GHSA-vf22-cm6g-p8j7 (published 2 December) and GHSA-m762-2pfj-vhg4, which described these checks as best-effort controls on what a command declares.

They added that the gate is wired on every path that registers the tool, so there is no configuration where `capture_command_output` skips it. They also described two related changes already in v0.14.0, released on 13 December: a startup warning whenever egress is off, which says that nothing confines where `capture_command_output`'s commands connect, and scope checks in the recording proxy under `ARTEX_EGRESS_POLICY` for HTTP clients that honour proxy environment variables. Raw sockets and tools such as `nc` ignore those variables, which is again what executor egress covers.

### My suggested fixes

- **No-target commands.** They declined to require a bound for commands with no extracted targets. A command that names no host is not a scope question, and most legitimate uses of the tool look like that, such as parsing saved output with `grep` or `jq`. Refusing them would make the tool hard to use without making it much safer.
- **Requiring executor egress.** They declined to make egress mandatory or to disable the tool when it is off. Egress confinement needs `serve` running as root on Linux with specific capabilities. Making it mandatory would remove the tool from their documented default setup, Claude Code using ARTEX over stdio as the operator's own user, and from macOS and Windows. In that setup the agent already has Claude Code's own Bash tool, which ARTEX does not gate, so the gate on `capture_command_output` is an extra guardrail there rather than the only control. The startup warning covers the warning part of my suggestion.
- **Where the point carries the most weight.** They identified `serve --web` running as an ordinary user, outside Docker and not as root. Web UI chat agents then have no Bash tool, so `capture_command_output` is their only shell, and only the textual gate and the operator's intercept rules stand in front of it. They documented this setup in [PR #712](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/712) and opened [issue #714](https://github.com/SREsAreHumanToo/ARTEX-CC/issues/714) on making the safe choice the default there. Issue #714 was closed as completed on 20 December by [PR #735](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/735), "chat: no `capture_command_output`, Bash or PowerShell for chat agents that cannot run as an unprivileged user".

They said they would reassess if, for example, there were a configuration where the textual gate is the only scope control and neither the documentation nor the startup warning makes that clear, or a command that names an out-of-scope host literally, connects to it, and still gets past both passes.

### Related work

The maintainers noted that a separate advisory on the same gate, [GHSA-hgvf-gp6m-wrx3](https://github.com/SREsAreHumanToo/ARTEX-CC/security/advisories/GHSA-hgvf-gp6m-wrx3), was opened on 2 December, before my report, and that its fix shipped in v0.14.1 on 15 December. That fix hardens how the gate reads shell syntax, and among other things refuses a network tool given a host it cannot know before the command runs, such as `nc $(...)` or `nmap $H`. They said it does not change the limitation above: a program that builds its own address at run time still gets past the textual gates, and executor egress remains the control for that.

## The dotted-path bug and the credit

The side note turned out to be the part that led to a code change. The maintainers agreed it was a real bug, but one that made the tool refuse legitimate commands rather than allow bad ones. `extractTargets` treated names such as `exploit.py`, `run.sh` and `outside-marker.txt` as hosts, while `checkCommand` does not. Once an engagement had scope rules, the tool refused ordinary commands like `python3 exploit.py` or `cat outside-marker.txt` with "command targets out-of-scope host". Because it fails closed, they classified it as a correctness bug rather than a security one. It also contradicted their documentation, which says a file name like `x.py` is not read as a target.

The fix is public in [PR #713](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/713), from [issue #710](https://github.com/SREsAreHumanToo/ARTEX-CC/issues/710). A dotted word is now read as a host only when it ends in a public suffix or a lab TLD and has no common file extension, so `python3 exploit.py` and `cat outside-marker.txt` run, while `echo out-of-scope.example.test` is still refused. The same change reworded documentation that said `capture_command_output` refuses targets outside the scope, so it now says the targets a command names, and links to executor egress.

The maintainers asked how I wanted to be credited. I asked to be credited as Punya Malaiya Jain, and on 21 December they confirmed that the dotted-path fix shipped in v0.14.2 with that credit ([changelog PR #750](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/750)). The [changelog on main](https://github.com/SREsAreHumanToo/ARTEX-CC/blob/main/CHANGELOG.md) lists the #710 fix under 0.14.2 and ends that entry with "Reported by Punya Malaiya Jain." The credit was added after the v0.14.2 tag, so the changelog at the v0.14.2 tag itself does not show it.

## Textual gates versus executor egress

The useful distinction from this exchange is between what a command says and what it does.

- A textual gate reads the command before it runs. It can reliably refuse a command that literally names an out-of-scope host, and it can be hardened to read more shell syntax, as v0.14.1 did. It cannot know an address that a program computes only when it runs.
- Executor egress acts on the traffic itself, so it does not depend on what the command text says. It is the control the documentation names for hosts a program works out at run time. It defaults to off outside Docker, and it has setup requirements, including running as root on Linux.

So the textual gates are a guardrail, and how much they matter depends on the deployment. Where executor egress is on, the runtime-address limitation is covered by it. Where it is off, the startup warning, the documentation and, for web UI chat agents, the operator's intercept rules and the defaults changed after issue #714 are what tell the operator, or decide, what stands in front of the tool.

I want to keep this precise. I did not enable or test executor egress, and nothing in my report or in this write-up shows a bypass of it.

## Timeline

| Date (2026) | Event |
| --- | --- |
| 13 Dec | I sent the private report to security@artex-cc.com. |
| 14 Dec | The maintainers acknowledged it and said they had reproduced the behaviour. |
| 15 Dec | v0.14.1 shipped the fix for the separate advisory GHSA-hgvf-gp6m-wrx3, opened 2 December. |
| 20 Dec | The maintainers sent their full assessment, fixed the dotted-path bug in PR #713, documented the non-root web UI setup in PR #712, and closed issue #714 via PR #735. With GHSA-hgvf-gp6m-wrx3 public, they lifted the embargo. |
| 21 Dec | I asked to be credited as Punya Malaiya Jain. The maintainers confirmed the dotted-path fix shipped in v0.14.2 with that credit. |

## Takeaways

- Say clearly what you tested and what you did not. Keeping the textual gates separate from executor egress made the assessment straightforward, and the maintainers said so.
- Harmless, offline tests were enough to establish the behaviour.
- A side note can be the part that gets fixed. The dotted-path observation was a correctness bug, and it is the change that carries my name.
- A documented limitation is still worth reporting when the default configuration leaves only the weaker control in place. Even when the outcome is "documented limitation", the discussion led to clearer documentation and safer defaults for one setup.

## Thanks

Thank you to the ARTEX-CC maintainers for reproducing the report quickly, for a detailed and transparent assessment, and for the credit.

## References

- Dotted-path fix: [PR #713](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/713), from [issue #710](https://github.com/SREsAreHumanToo/ARTEX-CC/issues/710)
- Documentation of the non-root web UI setup: [PR #712](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/712)
- Safer defaults for chat agents: [issue #714](https://github.com/SREsAreHumanToo/ARTEX-CC/issues/714), closed by [PR #735](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/735)
- Credit in the changelog: [PR #750](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/750), [CHANGELOG.md](https://github.com/SREsAreHumanToo/ARTEX-CC/blob/main/CHANGELOG.md)
- Related advisory: [GHSA-hgvf-gp6m-wrx3](https://github.com/SREsAreHumanToo/ARTEX-CC/security/advisories/GHSA-hgvf-gp6m-wrx3)
- Executor egress documentation: [artex-cc.com/docs/web-ui/#executor-egress](https://artex-cc.com/docs/web-ui/#executor-egress)
