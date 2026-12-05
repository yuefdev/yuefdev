# Open-source contributions

<!-- OSS:START -->
## Accepted upstream · 2026-12-05

**211 merged PRs across 98 external projects**, out of **231 total public merged PRs** including my own repositories.

## Featured accepted contributions

Projects are ordered by GitHub stars. Each link below is an actual merged PR; stars describe the project, not the size of my contribution.

| Project | Stars | Merged PRs | Latest accepted change |
| --- | ---: | ---: | --- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 317,013 | 1 | [fix: resolve OpenCode source imports and installed skills paths (#3115)](https://github.com/affaan-m/ECC/pull/3115) |
| [rust-lang/rust](https://github.com/rust-lang/rust) | 122,386 | 1 | [Fix typo in riscv64a23-unknown-linux-gnu platform docs (#162722)](https://github.com/rust-lang/rust/pull/162722) |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 88,872 | 1 | [fix: refresh once-a-day marker files on Windows (#4047)](https://github.com/rtk-ai/rtk/pull/4047) |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 64,539 | 1 | [fix(proxy): allow model instances in LiteLLM_EndUserTable validation (#41677)](https://github.com/BerriAI/litellm/pull/41677) |
| [jgm/pandoc](https://github.com/jgm/pandoc) | 47,230 | 1 | [TEI writer: use rend, not rendition, on milestone (#11873)](https://github.com/jgm/pandoc/pull/11873) |
| [agno-agi/agno](https://github.com/agno-agi/agno) | 43,397 | 1 | [\[fix\] Preserve dotted CSV names when reading streams (#12118)](https://github.com/agno-agi/agno/pull/12118) |

## Latest upstream merges

- **2026-12-04** · [PyGithub/PyGithub #3597](https://github.com/PyGithub/PyGithub/pull/3597) — Reject a zero step slice in `PaginatedList`
- **2026-12-04** · [k2-fsa/sherpa-onnx #4382](https://github.com/k2-fsa/sherpa-onnx/pull/4382) — rust: derive Serialize and Deserialize for OfflineW2vBertCtcModelConfig
- **2026-12-03** · [neuml/txtai #1764](https://github.com/neuml/txtai/pull/1764) — Fix SQL clauses that start with a unary operator
- **2026-12-03** · [agentclientprotocol/agent-client-protocol #3031](https://github.com/agentclientprotocol/agent-client-protocol/pull/3031) — fix(registry): preserve shape dimensions inside agent icons
- **2026-12-03** · [agno-agi/agno #12118](https://github.com/agno-agi/agno/pull/12118) — \[fix\] Preserve dotted CSV names when reading streams
<!-- OSS:END -->

## Automatic updates and verification

The [hourly GitHub Action](./.github/workflows/oss-contributions.yml) collects every page of merged PRs authored by `yuefdev` through GitHub's GraphQL API. Only public repositories are published. Upstream counts exclude repositories owned by `yuefdev`; the separate total includes them. Open and closed-but-unmerged PRs are excluded.

The six featured projects are selected by current GitHub star count, with a link to the latest accepted contribution in each. The latest-merges list is ordered by the actual merge timestamp. Contribution status does not imply a maintainer or core-team role.

[View the collected public data](./assets/generated/oss-data.json) · [Verify upstream merges on GitHub](https://github.com/pulls?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Ayuefdev+-user%3Ayuefdev)

The existing snapshot is retained if GitHub fails to return complete data. Refreshes commit only changed files; image URLs include a content hash to refresh cached profile images. To refresh locally with a GitHub token:

```sh
python3 .github/scripts/update_oss.py
```

The script uses `GH_TOKEN`; the workflow uses GitHub's built-in token and needs no additional secrets or services.

## Working approach

My contributions include bug fixes, regression tests, documentation and responses to review feedback. Individual PRs contain the implementation, discussion and verification evidence. I use AI-assisted development tools and disclose their use in contributions according to each project's policy.
