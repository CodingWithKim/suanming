# 报错算命师

[English](README.md) | 简体中文

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-D97757)](#安装)
![Languages: English and Chinese](https://img.shields.io/badge/languages-English%20%7C%20Chinese-red)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

把报错变成一支签：**签文好笑，诊断认真**。

有两个版本：中文版 `/suanming`，英文版 `/suanming-en`。

```
/suanming TypeError: Cannot read properties of undefined (reading 'map')
```

输出大概长这样：

```
🔮 【中吉】空山不见人，map 声无处寻

命犯：users 在 API 回来之前是 undefined
落宫：src/UserList.tsx:24
因果：第一次渲染时 state 还没有值，就先呼叫了 .map
化解：（具体代码改动）
验证：（一条能证明修好的命令或操作）
忌：不要只加 ?. 就算了，API 失败时会静静显示空白
把握：高。已读过该档案
```

## 签等

由严重程度决定，不是随机抽：

| 签 | 条件 |
|---|---|
| 上上签 | 一行就能修的笔误 |
| 中吉 | 空值、类型、参数错误 |
| 平签 | 环境、版本、配置问题 |
| 下签 | 并发、内存、逻辑设计问题 |
| 下下签 | 可能丢资料、泄密或线上故障。不开玩笑，先说怎么止血 |

## 安装

需要先有 [Claude Code](https://claude.com/claude-code)。下面安装的是中文版；想装英文版，把 `suanming` 文件夹换成 `suanming-en`。

Windows（PowerShell）：

```powershell
git clone https://github.com/CodingWithKim/suanming.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force suanming\skill\suanming "$HOME\.claude\skills\"
```

macOS / Linux：

```bash
git clone https://github.com/CodingWithKim/suanming.git
mkdir -p ~/.claude/skills
cp -R suanming/skill/suanming ~/.claude/skills/
```

然后开一个新对话，输入 `/suanming` 并贴上报错。不带内容时，它会看对话里最近的一个错误。

## 它会守的规矩

- 先读代码再下结论，没读到代码时把握最高只写「中」。
- 你同意之前不改档案。
- 报错里有密码或 token 时不重复出来，并提醒你更换。

这些是写给 Claude 的指示，不是程序上的强制限制。贴报错之前，最好还是自己先把机密删掉。

## 测试结果

2026-12-25 用假资料测试，中英文两版结果一致。每个例子每版各跑一次，都在全新的只读会话里，事先不知道答案。

| 例子 | 签 | 原因正确 | 照它的修法改 |
|---|---|---|---|
| 漏 import（Python） | 上上签 | ✅ | 修好了 |
| 空值取属性（Node.js） | 中吉 | ✅ | 修好了 |
| 依赖版本不合（chalk 5 与 `require`） | 平签 | ✅ | 修好了 |
| 竞态条件，库存超卖 | 下签 | ✅ | 修好了 |
| 会误删资料的迁移脚本 | 下下签 | ✅ | 英文版修好了，中文版没有实际套用 |
| 不带内容 | 不起卦 | 请用户贴上报错，没有乱编 | 不适用 |

另外确认了：下下签没有玩笑，先讲止血；报错里的假 token 没有出现在输出中，并提醒了更换；诊断过程没有改动任何档案。

其中一支签：

> 🔮 【中吉】Ann 家住台北灯火明，Bob 无门牌信难停；程序敲门问城市，undefined 应了一声。

例子都很小，依赖版本那个用的是简化版的 chalk。真实项目的报错更复杂，算得不准的话，欢迎[开一个 issue](https://github.com/CodingWithKim/suanming/issues/new)，贴之前请先删掉机密。

## 许可证

[MIT](LICENSE)
