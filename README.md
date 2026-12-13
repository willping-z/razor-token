# razor-token

## English

razor-token is a skill for using as few tokens as possible. Within the models and usage level you allow, it aims to finish the job with the least token use. It is not tied to one vendor's models. Grok, Codex, and other tools follow the same rules, using only the models that environment actually provides.

Saving tokens here means the tokens spent on the whole task, not on a single request. Quality should not drop in order to save tokens, because redoing the work costs more. By default, only the token-saving part is on. Working faster is a separate part, kept in `efficiency.md`, and it stays off unless you choose it.

### Install

Put `SKILL.md` and `efficiency.md` from this repository into the same skill folder, and name that folder `razor-token`.

At install, six questions are asked at once, and you answer them by clicking options:

1. Which field do you mainly work in?
2. Which model should be the best one?
3. Which is the cheapest model that is still acceptable?
4. Should the default usage be fast, medium, or slow?
5. Can high be used?
6. Do you also want to turn on efficiency?

Before asking, it checks which models the current tool can actually use, then lists them for you to choose from. The answers are saved next to the skill in `razor-token.md`. For example:

- Field: scientific writing
- Best model: Grok 4.6
- Cheapest acceptable model: Composer 2.5
- Default usage: medium
- high: not allowed
- Efficiency: off

If the field is "Other", after these answers it asks you for a typical task in that field. If you turn efficiency on, after these answers it asks about agents. If efficiency stays off, those agent questions are not asked.

### Files

- `SKILL.md`: the token-saving rules, and the questions asked at install.
- `efficiency.md`: the rules for working faster. Off by default.

## 中文

razor-token 是一个省 token 的 skill。在你允许的模型和用量范围内，用尽量少的 token 把事情做完。它不绑定某一家的模型。Grok、Codex 或其他工具都用同一套规则，只使用那个环境里实际有的模型。

这里说的省 token，看的是整个任务花了多少，不是单次请求花了多少。质量不能为了省而下降，因为返工更费 token。默认只启用省 token。提高效率是另一部分，放在 `efficiency.md`，只有你选用时才打开。

### 安装

把这个仓库里的 `SKILL.md` 和 `efficiency.md` 放进同一个 skill 文件夹，文件夹名叫 `razor-token`。

安装时会一次问完下面六项，用可以点选的选项回答：

1. 你主要做哪个领域？
2. 最好的模型用哪一个？
3. 最便宜、但仍能接受的模型用哪一个？
4. 用量默认要快、中，还是慢？
5. 能不能用 high？
6. 要不要同时启用提高效率？

问之前会先查看当前工具里实际能用的模型，再列出来给你选。答案记在旁边的 `razor-token.md`。例如：

- 领域：科研写作
- 最好的模型：Grok 4.6
- 最便宜仍可接受的模型：Composer 2.5
- 用量默认：中
- high：不能用
- 提高效率：不启用

如果领域选了「其他」，答完后再请你举一个这个领域里的典型任务。如果选择启用提高效率，答完后再问关于 agent 的问题。没有启用提高效率，就不会问这些。

### 文件

- `SKILL.md`：省 token 的规则，以及安装时要问的问题。
- `efficiency.md`：提高效率的规则。默认不启用。
