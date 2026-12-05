<img src="./assets/shanghai.webp" width="100%" alt="em0t in neon above the Huangpu River. A little robot codes at a window overlooking Shanghai." />

I build backend services and tools for **Claude Code** and **Codex**. When a test fails, I want the agent to see the same clues I’d look for in Vim.

### Three lines worth keeping

[RTK](https://github.com/rtk-ai/rtk) shortens command output to save tokens. It used to keep the name of a failing Go test but could lose *where* and *why* it failed. [My patch](https://github.com/rtk-ai/rtk/pull/994) keeps the file, line number and assertion together.

<a href="https://github.com/rtk-ai/rtk/pull/994"><img src="./assets/go-test.svg" width="100%" height="176" alt="Example from RTK pull request 994. TestFail failed at foo_test.go:42 because values differ after normalization. Open the patch." /></a>

**More patches** &nbsp; [Git diff headers](https://github.com/rtk-ai/rtk/pull/993) · [Go build errors](https://github.com/rtk-ai/rtk/pull/992) · [Untracked files](https://github.com/rtk-ai/rtk/pull/991)
