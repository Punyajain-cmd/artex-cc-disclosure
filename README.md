# ARTEX-CC: textual scope gates, executor egress, and a dotted-path fix

*Punya Malaiya Jain*

On 13 December 2026 I privately reported how the textual engagement-scope checks on ARTEX-CC's `capture_command_output` tool behave for commands that name no host and for commands that build an address at run time (tested at commit `87618cac3c`).

**What I tested.** Offline, in a no-network bubblewrap sandbox, with a scope store that denies every named target, using only harmless marker-file and echo commands.

- A hostless local write (`touch` of a marker file with no dots in its name) ran. Neither textual pass found a target, so scope was never consulted.
- `echo out-of-scope.example.test` was blocked.
- A command that built an IPv4 address at run time with `printf` and only echoed it was allowed, because no IP or domain literal appeared in the inspected text.
- Side note: a local path whose basename contains a dot, such as `outside-marker.txt`, could be parsed as a domain.

I did not enable or test executor egress (`ARTEX_EXEC_EGRESS=scope`), and this is not a claim that it can be bypassed.

**What the maintainers concluded (20 December).** They reproduced all three observations on `87618cac`, v0.14.0 and v0.14.1. They treated the runtime-address behaviour as a documented limitation of the textual gate: the gate reads what a command names, not what a program computes at run time, and `ARTEX_EXEC_EGRESS=scope` is the control that confines traffic. No new advisory was issued. They declined to refuse no-target commands or to make egress mandatory, and they documented the setup where the point matters most, `serve --web` as an ordinary user outside Docker ([PR #712](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/712), [issue #714](https://github.com/SREsAreHumanToo/ARTEX-CC/issues/714), closed by [PR #735](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/735)).

**The dotted-path bug.** The maintainers agreed the side note was a real bug, but a correctness one: it made the tool refuse legitimate commands such as `python3 exploit.py` once an engagement had scope rules. Fixed in [PR #713](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/713) and shipped in v0.14.2, credited to Punya Malaiya Jain ([changelog PR #750](https://github.com/SREsAreHumanToo/ARTEX-CC/pull/750)).

**Disclosure.** The maintainers lifted the embargo on 20 December 2026.

Links: [CHANGELOG.md](https://github.com/SREsAreHumanToo/ARTEX-CC/blob/main/CHANGELOG.md) · [GHSA-hgvf-gp6m-wrx3](https://github.com/SREsAreHumanToo/ARTEX-CC/security/advisories/GHSA-hgvf-gp6m-wrx3) (a separate, earlier advisory on the same gate)
