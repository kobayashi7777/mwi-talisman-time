# MWI 符石 · 宝珠计算器（GitHub Pages 静态版）

纯静态站点，直接把这个压缩包里的全部文件放到 GitHub 仓库根目录，开启 GitHub Pages 即可：
Settings → Pages → Build and deployment → Deploy from a branch → 选择分支和根目录 `/ (root)`。

## 文件结构

- `index.html` —— 页面本体（界面 + 计算引擎），不需要构建
- `data/modifiers.js` —— 词缀库数据，可单独调整：
  - `types.combat` / `types.skilling` 两个词缀池互不混用
  - `modifiers[].w` 词条权重（抽取概率 ∝ w，权重和由页面自动求和）
  - `modifiers[].v` 基础数值（1 级数值；百分比词条写小数，如 0.02 = 2%）
  - `modifiers[].desc` 特殊词条效果说明（`{{value}}` 按 1 级数值代入）
  - `gradeWeights` 等级权重；`gradeMultipliers` 等级倍率

改完 `data/modifiers.js` 直接提交推送即可生效，不用改 `index.html`。
