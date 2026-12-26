# Smart Money

Smart Money is an Agent Skill for NFL survivor pools, pick’em, fantasy start/sit decisions, and sports betting analysis. It checks current odds, stats, injuries, and weather, then gives a concise pick with reasoning and source links.

## Betting disclaimer

Smart Money provides analysis for informational purposes only and offers no betting advice. Do not rely on its output when betting your own money.

## Quick start in Codex

1. Clone this repository and open the `SmartMoney` folder in Codex.

   ```sh
   git clone https://github.com/BrennanPisaric/SmartMoney.git
   cd SmartMoney
   ```

2. Mention `$smart-money` in your prompt and tell it what decision you’re making.

Codex discovers the [skill file](.agents/skills/smart-money/SKILL.md) in this repository. To use it across projects, copy the entire `smart-money` folder to `~/.agents/skills/` in your home directory. [Codex skill setup](https://learn.chatgpt.com/docs/build-skills)

## Example prompts

- **Survivor pool** — “Use `$smart-money` for this Sunday’s NFL slate. I’ve already used the Bills, Chiefs, and Eagles. Pick one team and give me a backup. My pool runs through Week 18.”
- **Spread** — “Use `$smart-money` to evaluate the Bills at −3.5 for −110 against Miami. Check injuries and weather, show the current line, and tell me what would change the pick.”
- **Fantasy** — “Use `$smart-money` to choose a flex starter between [player A] and [player B] in half-PPR. Include a fallback if either player is questionable.”

For the most relevant answer, include the game date or week, your pool rules or fantasy scoring, and the exact line and price if you’re evaluating a bet.

## Other assistants

- **Claude Code** — Copy the `smart-money` folder to `~/.claude/skills/` and invoke `/smart-money`. [Claude Code skill setup](https://code.claude.com/docs/en/skills)
- **GitHub Copilot CLI** — Open Copilot CLI from the cloned repository and ask it to use `/smart-money`. [Copilot CLI skill setup](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- **Chat assistants** — Paste the body of [`SKILL.md`](.agents/skills/smart-money/SKILL.md) into a chat with web search enabled, then ask your question.

## What to expect

Smart Money leads with a pick, lean, or pass and links to the facts that drove it. Live lines, injury updates, and forecasts depend on the assistant’s web access. If browsing is unavailable, provide the data you want it to evaluate for a conditional answer.

## License

[MIT](LICENSE)
