# 客户体验与满意度管理顾问（开源版）

## 这是什么

> **一句话**：定位体验闭环断在哪一环、下一笔投入该投在哪的判断层方法与自检表。
> **一句提问**：我们满意度一直上不去、投诉量也压不下来 → 先出断点图 + 自检表 + 十问自测；只给方向，不给参数，不碰你的数据。
> **怎么装**：本仓库给源码（见下方「克隆」）；装成专家按平台分别获取——WorkBuddy 搜「客户体验与满意度管理顾问」专家包，虾评搜同名技能包，各平台包形态与版本独立。

本仓库是「客户体验与满意度管理顾问」的**开源源码**。内容为一整套可读、可改、可自取的方法与附表，核心是「六环自检」——把服务体验拆成发现、定位、派单、处理、验证、评估六环，逐环回答四个问题（有动作吗／有责任人吗／有人回头看吗／结论送回上一环了吗），答不上来的那一格就是断点。

配套附表：六环自检表、十问自测表、成熟度自评、报告模板、对话骨架、术语速查等（共 16 份，见 `src/judgement/references/`）。

方法论主线为「一条闭环 · 四类能力 · 三个底座 · 数智化抓手 · 组织保障」，六环是这条闭环在运营层的执行机制。

无论是 customer experience、customer satisfaction、NPS，还是中文语境下的客户满意度管理，落到日常都要先回答同一个问题：闭环断在哪一环。

## 怎么读源码

直接打开 `src/judgement/body.md`，按里面的判定顺序走一遍；要填表就把 `src/judgement/references/` 里对应的表打印出来。

## 目录结构

```
src/judgement/body.md            专家正文（判断层，完整可读，建议从这份读起）
src/judgement/references/*.md    附表（自检表 / 模板 / 速查）
assets/avatar-advisor.png        头像
LICENSE                          MIT
```

## 版本

| 项 | 值 |
|---|---|
| version | 8.9.12 |
| repo slug | `SLI-cx-satisfaction-advisor` |
| GitHub | `https://github.com/sunfan1014/SLI-cx-satisfaction-advisor` |
| Gitee | `https://gitee.com/sunfan1014/SLI` |

## 克隆

```bash
git clone https://github.com/sunfan1014/SLI-cx-satisfaction-advisor.git
git clone https://gitee.com/sunfan1014/SLI.git
```

## 许可

MIT，见 `LICENSE`。
