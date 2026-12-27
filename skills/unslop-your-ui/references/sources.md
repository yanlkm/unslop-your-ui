# Sources, credits and maintenance

Version 1.1.0 · Unslop your UI

## Credits

The topics of the 30 rules and their before/after examples come from the video series *How to unslop your UI* by **Gokhan Kurt** ([X](https://x.com/gkurttech), [GitHub](https://github.com/gkurt)).

- [Part 1](https://x.com/gkurttech/status/2136014514784989589) · rules 01 to 10
- [Part 2](https://x.com/gkurttech/status/2136422260567314558) · rules 11 to 20
- Part 3 · rules 21 to 30. Direct link not known yet. See [the author’s X profile](https://x.com/gkurttech).

[yanlkm](https://github.com/yanlkm) turned them into a skill and wrote the method, exceptions, checks and test cases.

This is an independent project. Gokhan Kurt has not endorsed it.

No video, screenshot or other media from the series is included. Check rights before redistributing that media or using it in a shipped product.

## Index

Timecodes start at zero for each video. Source titles are quoted for traceability.

| Rule | Part | Source title | Timecodes in order |
|---|---|---|---|
| [UI-01](hierarchy.md) | 1 | No colored left borders | 00:04 · 00:06 |
| [UI-02](language.md) | 1 | Delete extra text | 00:08 · 00:11 |
| [UI-03](interaction.md) | 1 | Never nest modals | 00:14 · 00:18 |
| [UI-04](language.md) | 1 | Write plain copy | 00:20 · 00:22 |
| [UI-05](hierarchy.md) | 1 | Critique it, then delete more | 00:25 · 00:28 |
| [UI-06](hierarchy.md) | 1 | Badges are for exceptions | 00:30.5 · 00:33 |
| [UI-07](states.md) | 1 | No layout shift | 00:35 · 00:36 · 00:38 · 00:39 |
| [UI-08](interaction.md) | 1 | Make the full row clickable | 00:41 · 00:44 |
| [UI-09](interaction.md) | 1 | Study real apps | 00:47 · 00:49 · 00:51 |
| [UI-10](states.md) | 1 | Use one skeleton | 00:53 · 00:55 · 00:56 |
| [UI-11](hierarchy.md) | 2 | No glows or gradients | 00:04 · 00:06 |
| [UI-12](composition.md) | 2 | Emoji are not icons | 00:08 · 00:11 |
| [UI-13](states.md) | 2 | No fake live dots | 00:13 · 00:16 |
| [UI-14](language.md) | 2 | No eyebrow labels | 00:18 · 00:21 |
| [UI-15](composition.md) | 2 | Fix your scrollbar | 00:24 · 00:26 |
| [UI-16](language.md) | 2 | Buttons name the action | 00:29 · 00:32 |
| [UI-17](composition.md) | 2 | Use fewer font sizes | 00:35 · 00:37 |
| [UI-18](language.md) | 2 | Avoid unusual characters | 00:39 · 00:42 |
| [UI-19](language.md) | 2 | Don’t invent numbers | 00:45 · 00:48 |
| [UI-20](interaction.md) | 2 | Reuse components | 00:50 · 00:54 |
| [UI-21](composition.md) | 3 | Don’t draw your photos | 00:04 · 00:07 |
| [UI-22](language.md) | 3 | Never use the sparkles icon | 00:09 · 00:12 |
| [UI-23](states.md) | 3 | Write dates and numbers one way | 00:14 · 00:17 |
| [UI-24](hierarchy.md) | 3 | Use color only for meaning | 00:19 · 00:22 |
| [UI-25](interaction.md) | 3 | Highlight rows on hover | 00:25 · 00:27 |
| [UI-26](hierarchy.md) | 3 | One primary button | 00:30 · 00:32 |
| [UI-27](language.md) | 3 | Delete AI words | 00:34.4 · 00:38 |
| [UI-28](composition.md) | 3 | Use fewer borders | 00:40 · 00:43 |
| [UI-29](composition.md) | 3 | Keep every page the same width | 00:46 · 00:48.3 |
| [UI-30](composition.md) | 3 | Align everything exactly | 00:52 · 00:54 |

## Extending the skill

Keep existing IDs stable. For a new video, first check whether it adds a distinct decision or qualifies an existing one. For a distinct rule, assign the next ID, record the source and timecodes, describe the evidence, recommended move, exception and observable check. Add one ambiguous example that should not trigger the default. Update the rule map, linked reference and calibration cases. Verify links and compare the new behavior against existing tasks. Avoid loading all examples into routine requests.
