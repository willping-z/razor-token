# razor-token

## English

razor-token is a skill for using as few tokens as possible. Within the models and usage level you allow, it aims to finish the job with the least token use. It is not tied to one vendor's models. Grok, Codex, and other tools follow the same rules, using only the models that environment actually provides.

Saving tokens here means the tokens spent on the whole task, not on a single request. Quality should not drop in order to save tokens, because redoing the work costs more. By default, only the token-saving part is on. Working faster is a separate part, kept in `efficiency.md`, and it stays off unless you choose it.

### Install

1. Copy `SKILL.md`, `efficiency.md`, and `setup.md` from this repository into one skill folder named `razor-token`.
2. Put that folder in the skills directory your tool reads:

| Tool | Personal (all projects) | Project only |
| --- | --- | --- |
| Codex | `~/.agents/skills/razor-token/` | `.agents/skills/razor-token/` |
| Grok Build (Cursor) | `~/.grok/skills/razor-token/`, `~/.cursor/skills/razor-token/`, or `~/.agents/skills/razor-token/` | `.grok/skills/`, `.cursor/skills/`, or `.agents/skills/` |
| Claude Code | `~/.claude/skills/razor-token/` | `.claude/skills/razor-token/` |

For example, with Codex:

```bash
git clone https://github.com/willping-z/razor-token.git
mkdir -p ~/.agents/skills/razor-token
cp razor-token/SKILL.md razor-token/efficiency.md razor-token/setup.md ~/.agents/skills/razor-token/
```

### Check that it is installed

Start a new session and ask the tool which skills are available, or type `/` or `$` and look for `razor-token`. Then ask it to use razor-token on a small task. On first use, if there is no `razor-token.md` yet, it asks six setup questions at once, answered by clicking options or replying with numbers:

1. Which kinds of work do you mainly do?
2. Which model should be the best one?
3. Which is the cheapest model that is still acceptable?
4. What should the default usage level be: low, medium, or high?
5. May high, or any higher level, be used?
6. Do you also want to turn on efficiency?

Before asking, it checks which models the current tool can actually use, then lists them for you to choose from. The answers are saved next to the skill in `razor-token.md`. Once that file exists, the questions are not asked again. For example:

- Work: research and academic writing
- Best model: Grok 4.6
- Cheapest acceptable model: Composer 2.5
- Default usage: medium
- high: not allowed
- Efficiency: off

If you pick "Other" for the kind of work, after these answers it asks you for a typical task. If you turn efficiency on, after these answers it asks about agents. If efficiency stays off, those agent questions are not asked.

`razor-token.md` holds your personal choices. Do not commit it to a shared repository.


### Results

On five review tasks, with the model fixed to Grok 4.6, the wasteful procedure, the careful procedure, efficiency off, and efficiency on were run in one batch:

With efficiency off:

- Token use was about 60.9% lower than a wasteful procedure, and about 5.3% higher than a careful procedure without this skill.
- Completion time was about 46.7% shorter than the wasteful procedure, and about 45.8% shorter than the careful procedure.

With efficiency on:

- Token use was about 50.8% lower than a wasteful procedure, and about 32.3% higher than a careful procedure without this skill.
- Completion time was about 32.5% shorter than the wasteful procedure, and about 31.4% shorter than the careful procedure.
- Compared with efficiency off, token use was about 25.7% higher, and completion time was about 26.6% longer.

### Files

- `SKILL.md`: the token-saving rules, and how to load the settings.
- `setup.md`: the setup questions. Read only when settings are missing or you want to change them.
- `efficiency.md`: the rules for working faster. Off by default.
- `results.md`: the measured estimates. Read only when someone asks how many tokens were saved, or how much efficiency improved.

## 中文

razor-token 是一个省 token 的 skill。在你允许的模型和用量范围内，用尽量少的 token 把事情做完。它不绑定某一家的模型。Grok、Codex 或其他工具都用同一套规则，只使用那个环境里实际有的模型。

这里说的省 token，看的是整个任务花了多少，不是单次请求花了多少。质量不能为了省而下降，因为返工更费 token。默认只启用省 token。提高效率是另一部分，放在 `efficiency.md`，只有你选用时才打开。

### 安装

1. 把这个仓库里的 `SKILL.md`、`efficiency.md` 和 `setup.md` 复制到同一个 skill 文件夹，文件夹名叫 `razor-token`。
2. 把这个文件夹放进你的工具读取 skill 的目录：

| 工具 | 个人（所有项目可用） | 仅当前项目 |
| --- | --- | --- |
| Codex | `~/.agents/skills/razor-token/` | `.agents/skills/razor-token/` |
| Grok Build (Cursor) | `~/.grok/skills/razor-token/`、`~/.cursor/skills/razor-token/` 或 `~/.agents/skills/razor-token/` | `.grok/skills/`、`.cursor/skills/` 或 `.agents/skills/` |
| Claude Code | `~/.claude/skills/razor-token/` | `.claude/skills/razor-token/` |

以 Codex 为例：

```bash
git clone https://github.com/willping-z/razor-token.git
mkdir -p ~/.agents/skills/razor-token
cp razor-token/SKILL.md razor-token/efficiency.md razor-token/setup.md ~/.agents/skills/razor-token/
```

### 确认装好了

新开一个会话，问工具现在有哪些 skill，或者输入 `/` 或 `$`，看列表里有没有 `razor-token`。然后让它用 razor-token 做一个小任务。第一次使用时，如果还没有 `razor-token.md`，它会一次问完下面六项，用点选或回复编号回答：

1. 你主要做哪几类工作？
2. 最好的模型用哪一个？
3. 最便宜、但仍能接受的模型用哪一个？
4. 默认用量用哪一档：省、中，还是高？
5. 能不能用 high 或更高档？
6. 要不要同时启用提高效率？

问之前会先查看当前工具里实际能用的模型，再列出来给你选。答案记在旁边的 `razor-token.md`。这个文件已经存在时，不会再问。例如：

- 领域：科研写作
- 最好的模型：Grok 4.6
- 最便宜仍可接受的模型：Composer 2.5
- 用量默认：中
- high：不能用
- 提高效率：不启用

如果工作类型选了「其他」，答完后再请你举一个典型任务。如果选择启用提高效率，答完后再问关于 agent 的问题。没有启用提高效率，就不会问这些。

`razor-token.md` 存的是你个人的选择，不要提交到共享仓库。


### 结果

在五个审查任务上，模型固定为 Grok 4.6。浪费的做法、认真的做法、提高效率关闭、提高效率打开，四组在同一批运行：

提高效率关闭：

- 与浪费的做法相比，token 用量约少 60.9%；与不用这个 skill 的认真做法相比，token 用量约多 5.3%。
- 与浪费的做法相比，完成时间约少 46.7%；与认真做法相比，完成时间约少 45.8%。

提高效率打开：

- 与浪费的做法相比，token 用量约少 50.8%；与不用这个 skill 的认真做法相比，token 用量约多 32.3%。
- 与浪费的做法相比，完成时间约少 32.5%；与认真做法相比，完成时间约少 31.4%。
- 与同一批里提高效率关闭相比，token 用量约多 25.7%，完成时间约长 26.6%。

### 文件

- `SKILL.md`：省 token 的规则，以及怎样读取设置。
- `setup.md`：设置问题。只在缺少设置或要修改设置时读取。
- `efficiency.md`：提高效率的规则。默认不启用。
- `results.md`：测到的估计。只在有人问省了多少 token，或效率提升了多少时读取。

## License

MIT. See [LICENSE](LICENSE).
