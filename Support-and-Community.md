# Support and Community

tasklane is free, open-source, pre-release software, and help comes from its public repository: GitHub Discussions for questions and ideas, GitHub Issues for bugs, a private route for security problems, and pull requests for contributions. This page says where to go for what, how to write a report that can be acted on, how to contribute, how to support the project, and what the license and third-party notices are.

## Where to go

| You want to | Go to |
|---|---|
| Ask a question or share an idea | [GitHub Discussions](https://github.com/kunci115/tasklane/discussions) |
| Report a bug or suggest a feature | [GitHub Issues](https://github.com/kunci115/tasklane/issues) |
| Report a security problem | GitHub's **Report a vulnerability** feature on the repository (the Security tab). It is private. Do not open a public issue |
| Contribute code, a plug-in or a fix | A pull request ([Development](Development)) |
| Tell the project what you saw in a real run | An issue, using the [real-run checklist](https://github.com/kunci115/tasklane/blob/main/docs/real-run-checklist.md) |
| Support the project | [Ko-fi](https://ko-fi.com/tasklaneproject) |
| Read the docs first | This wiki, [Troubleshooting](Troubleshooting) and [FAQ](FAQ) |

## Security reports

tasklane is pre-release software. Report a security concern privately through GitHub's "Report a vulnerability" feature on the repository, not in a public issue. These design rules are what every change must keep, so a report that shows one broken is the most useful kind:

- Agents never hold secrets and never push or merge; separate runners do, with short-lived per-run tokens.
- Approvals never come from a timeout or from free text; only from authorised users.
- Ticket text, attachments and chat messages are untrusted input.

[Safety Model](Safety-Model) explains the rules and lists the residual risks that are already known.

## Writing a report that can be acted on

A useful issue says:

1. **The version**: the image tag, or the `version` line of `Cargo.toml` in your checkout.
2. **How you run it**: Docker Compose or from source, and whether you use the Docker sandbox.
3. **What you did, what you expected and what happened.** For a ticket that went wrong, the ticket's timeline and the reason it stopped (the ticket page shows it) are the most useful facts.
4. **The output of `tasklane doctor`** and the log lines around the problem (`docker compose -f docker-compose.prod.yml logs tasklane`).
5. **Whether it is a stand-in or a real run**: the [roadmap](Roadmap-and-Status) lists what has only run against stand-ins, and a report from a real run of those is especially welcome.

Remove tokens, keys, the admin token and private repository names before you paste anything. Logs hold job and ticket ids, not secrets, but check anyway.

## Contributing

New ticket sources and agent engines are the most useful contributions, and so are reports of real runs. Before you start:

- Open an issue to say which plug-in you take, so work is not duplicated ([Writing a Plugin](Writing-a-Plugin)).
- Run the same checks CI runs: format, clippy with warnings as errors, the tests, the plug-in tests ([Development](Development)).
- Keep the threat model's rules true in every change; a change that weakens one needs a design discussion first.
- Add a CHANGELOG entry in the same change.
- Tests that depend on a real service must say so and be skipped by default.

## Supporting the project

tasklane is free (Apache-2.0). If it is useful to you or your team, you can support its development on Ko-fi: <https://ko-fi.com/tasklaneproject>. Bug reports, test runs on real repositories and pull requests help just as much.

## License and third-party notices

tasklane is licensed under the **Apache License 2.0** ([LICENSE](https://github.com/kunci115/tasklane/blob/main/LICENSE)).

The console bundles three typefaces, served from the binary with no external font requests. All are under the SIL Open Font License 1.1, and the license texts are in `crates/tasklane-server/assets/fonts/`:

| Font | Use | License file |
|---|---|---|
| Inter | Body text | `OFL-Inter.txt` |
| JetBrains Mono | Code and labels | `OFL-JetBrainsMono.txt` |
| Chakra Petch | Headings | `OFL-ChakraPetch.txt` |

The list is in [docs/THIRD_PARTY.md](https://github.com/kunci115/tasklane/blob/main/docs/THIRD_PARTY.md). The Rust and Python dependencies are listed in `Cargo.toml` and `Cargo.lock`; the shipped plug-ins use only the Python standard library.

## See also

- [Troubleshooting](Troubleshooting) for the usual problems
- [Releases](Releases) for what changed
- [Home](Home) for all pages

Source of truth in the repository: [SECURITY.md](https://github.com/kunci115/tasklane/blob/main/SECURITY.md), [CONTRIBUTING.md](https://github.com/kunci115/tasklane/blob/main/CONTRIBUTING.md), [README.md](https://github.com/kunci115/tasklane/blob/main/README.md), [docs/THIRD_PARTY.md](https://github.com/kunci115/tasklane/blob/main/docs/THIRD_PARTY.md), [.github/FUNDING.yml](https://github.com/kunci115/tasklane/blob/main/.github/FUNDING.yml).
