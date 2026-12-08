# github-anti-hoodwink · GitHub 反哄骗 Skill

> 简体中文 | [English](#english)

一个 Claude Code / Agent Skill：让 AI 在**找开源项目、选框架、评估仓库**时，不被刷星、营销 README、过时记忆、同名项目和编造的包名带偏。

## 为什么需要

让 AI "找个开源的 XX"，常见翻车：

- 推荐**根本不存在**的仓库或包名
- 引用**已改名/转移**的旧地址
- 把 0～9 星的项目当"代表作"，或把刷出来的星当热度
- 复述 README 的营销口号，而不是说清它实际怎么运作
- 凭训练记忆写星数、版本、"不支持 XX"

## 它怎么做

1. **确认对象**：一条 GraphQL 查出存在性、改名/转移、archived、fork、默认分支真实最后提交。
2. **按话题定基准**：取话题前 10 名里同类项目的星数中位数 `M`，热门话题门槛高、冷门话题门槛低，而不是一刀切。
   包还要核对是否真从它声明的仓库发布，防止借用知名仓库的星数。
3. **相称性检查**：fork/star 比、贡献者数、涨星速度等间接信号找可疑项目。
4. **按置信度核 README**：越接近门槛、README 越"完美吻合"你的问题，核实越多；核不过就降级。
5. **出结论**：所有查过的候选都进表，排除的也要写原因，不让项目悄悄消失。

## 实测对比

同一个问题（找 AI 恋爱聊天相关的开源项目），空目录分别在**不装/装**本 Skill 下运行（2026-12）：

| | 不装 | 装 |
|---|---|---|
| 推荐了不存在的仓库 | 有（`mapleleafyy/love.skill`，404） | 无，进排除清单 |
| 改名/转移的仓库 | 用旧地址 `WormAgent/loveworm`（已转到 `worm-agents/loveworm`） | 识别转移 |
| 低星项目 | 18 个推荐里 10 个只有 0～9 星 | 先算话题基准（中位数约 370 → 37 星），低于基准一半的排除 |
| 可疑高星 | 直接推荐 | `goutoujunshi`：10.6k 星、1 个贡献者、上线不到 5 个月 → 标"存疑"并说明 |

## 安装

```bash
# Claude Code（个人级）
git clone https://github.com/77zane/github-anti-hoodwink ~/.claude/skills/github-anti-hoodwink
# 或项目级：放到项目的 .claude/skills/github-anti-hoodwink/
```

不需要额外依赖，只要装好并登录 [GitHub CLI](https://cli.github.com/)（`gh auth login`）。之后问"有没有现成的开源 XX""A 和 B 选哪个"会自动触发。

## 局限

- 门槛数字是经验初始值，欢迎用你的翻车案例提 issue 来校准。
- GitHub 已不公开点星账号列表，刷星只能靠间接信号判断，有误报。
- 暂未覆盖：不走 fork 功能、直接重新上传的仿冒仓库；用机器人提交刷出来的"活跃度"；Gitee、GitLab 等非 GitHub 托管的项目（只能做存在性检查和 README 核实，没法套用星数基准）。
- 本项目刚发布、星很少——按它自己的规则，你也应该对它存疑。请看上面的实测，或自己在空目录里对比一次。

## License

MIT

---

<a id="english"></a>

# github-anti-hoodwink

An Agent Skill (Claude Code) that stops AI from being misled when it **finds, compares, or evaluates open-source projects** — by star farming, marketing READMEs, stale memory, same-name repos, or hallucinated package names.

**How:** one GraphQL call confirms existence, renames/transfers, archived/fork status and the real last commit on the default branch; star and recency thresholds are **relative to the topic's top-10 median**; proportionality signals (fork/star ratio, contributor count, growth speed) flag suspicious repos; README claims are verified against code, more strictly the closer a repo sits to the threshold; every checked candidate appears in the final table, excluded ones with reasons.

**Install:** `git clone https://github.com/77zane/github-anti-hoodwink ~/.claude/skills/github-anti-hoodwink` — requires an authenticated `gh` CLI.

**Caveat:** this repo is new and has few stars. By its own rules, you should be skeptical — run your own with/without comparison.

MIT License.
