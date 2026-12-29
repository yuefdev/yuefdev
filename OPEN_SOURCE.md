# Open-source contributions

<!-- OSS:START -->
## Accepted upstream · 2026-12-29

**254 merged PRs across 114 external projects**, out of **284 total public merged PRs** including my own repositories.

## Featured accepted contributions

Projects are ordered by GitHub stars. Each link below is an actual merged PR; stars describe the project, not the size of my contribution.

| Project | Stars | Merged PRs | Latest accepted change |
| --- | ---: | ---: | --- |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 331,681 | 1 | [fix: resolve OpenCode source imports and installed skills paths (#3115)](https://github.com/affaan-m/ECC/pull/3115) |
| [rust-lang/rust](https://github.com/rust-lang/rust) | 122,457 | 1 | [Fix typo in riscv64a23-unknown-linux-gnu platform docs (#162722)](https://github.com/rust-lang/rust/pull/162722) |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 91,697 | 1 | [fix: refresh once-a-day marker files on Windows (#4047)](https://github.com/rtk-ai/rtk/pull/4047) |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | 66,370 | 1 | [fix(proxy): allow model instances in LiteLLM_EndUserTable validation (#41677)](https://github.com/BerriAI/litellm/pull/41677) |
| [rust-unofficial/awesome-rust](https://github.com/rust-unofficial/awesome-rust) | 62,022 | 1 | [Add yuefdev/ssd-sentinel to System tools (#3166)](https://github.com/rust-unofficial/awesome-rust/pull/3166) |
| [jgm/pandoc](https://github.com/jgm/pandoc) | 47,443 | 1 | [TEI writer: use rend, not rendition, on milestone (#11873)](https://github.com/jgm/pandoc/pull/11873) |

## Latest upstream merges

- **2026-12-28** · [duke-git/lancet #466](https://github.com/duke-git/lancet/pull/466) — fix(package): \[datetime\] keep BeginOfDay on the requested date
- **2026-12-26** · [wneessen/go-mail #637](https://github.com/wneessen/go-mail/pull/637) — fix: preserve EML attachment filenames with MIME parameter parsing
- **2026-12-23** · [HappyFox001/CleanJepa #265](https://github.com/HappyFox001/CleanJepa/pull/265) — fix(eval): reject non-finite features before ranking
- **2026-12-22** · [neuml/txtai #1942](https://github.com/neuml/txtai/pull/1942) — Preserve large integer IDs when a Tabular record omits an ID
- **2026-12-20** · [go-echarts/go-echarts #611](https://github.com/go-echarts/go-echarts/pull/611) — fix(opts): marshal toolboxes with only custom tools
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
