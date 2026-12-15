# 大虾数独（Daxia Sudoku）

纯前端单文件网页数独，零依赖、零联网，双击 `index.html` 即可运行；本仓库用于 GitHub Pages 发布。

## 在线玩
GitHub Pages 发布后访问（仓库名决定地址）：
`https://<你的GitHub用户名>.github.io/daxia-sudoku/`

## 功能
- 五档难度（简单/普通/困难/专家/大师），每局保证唯一解
- 撤销、擦除、笔记、一键笔记、智能提示
- 智能提示：用真实解法（唯一候选数、宫/行/列摒除、综合分析）推理，高亮相关行列宫，附解法学习说明
- 1–9 数字剩余计数、错误 3 次判负、完成判定与结算、自动存档、键盘操作

## 文件
- `index.html`：全部 HTML/CSS/JS，单文件
- `.nojekyll`：告知 GitHub Pages 跳过 Jekyll，原样发布
