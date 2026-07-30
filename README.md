# task-methodology

一份給 [Claude Code](https://claude.com/claude-code) 用的通用做事方法論 Skill,不限定任何專案或程式語言。

涵蓋三件事:

1. **接到任務時,兩種做法怎麼選**——跟需求提出者討論架構後照做,還是先調研市面現成做法再統整模仿。
2. **反 AI 芭樂樣板設計原則**——避免落入 AI 生成介面常見的幾種樣板(暖米色襯線大標題、近黑背景螢光配色、報紙式排版),以及動工前的兩階段設計計畫流程。
3. **動畫與無障礙的濃縮檢查清單**。

## 安裝

複製 `SKILL.md` 到你的 Claude Code skills 資料夾:

**全域安裝(所有專案都能用)**

```bash
mkdir -p ~/.claude/skills/task-methodology
curl -o ~/.claude/skills/task-methodology/SKILL.md \
  https://raw.githubusercontent.com/blackdogii/task-methodology-skill/main/SKILL.md
```

**只在單一專案安裝**

```bash
mkdir -p .claude/skills/task-methodology
curl -o .claude/skills/task-methodology/SKILL.md \
  https://raw.githubusercontent.com/blackdogii/task-methodology-skill/main/SKILL.md
```

安裝後 Claude Code 會依 `SKILL.md` 開頭的 `description` 自動判斷觸發時機,不需要額外設定。

## 授權

MIT License,詳見 [LICENSE](./LICENSE)。
