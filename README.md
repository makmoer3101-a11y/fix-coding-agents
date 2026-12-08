[![One Sentence That Fixes Coding Agents](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![Rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/makmoer3101-a11y/fix-coding-agents/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![Reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/makmoer3101-a11y/fix-coding-agents/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

# One Sentence That Fixes Coding Agents

One system prompt line, 96 characters, aimed at the fix that works for reasons nobody can explain. Written for make.fun's ["One Sentence That Fixes Coding Agents" bounty](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b) ($2 in USDC).

## The line

> If the change works but you cannot say why in one sentence, revert it and find the reason first.

## How it runs

`main.ts` (Node 22, no network, deterministic) writes exactly that line to `/output/entry.txt`:

```sh
node main.ts
```
