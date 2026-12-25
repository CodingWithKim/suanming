# 报错算命师

把报错变成一支签：**签文好笑，诊断认真**。

*A Claude Code skill (in Chinese) that turns error messages into fortune slips with a real diagnosis.*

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

需要先有 [Claude Code](https://claude.com/claude-code)。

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

## 许可证

[MIT](LICENSE)
