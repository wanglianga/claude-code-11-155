# 验证记录（实际执行）

日期：2026-12-05。环境：容器内 Linux（WSL2），Node v22.14.0 / npm 10.9.2（`/opt/node-22/bin`），npm 源 `https://registry.npmmirror.com`。项目依赖已安装于 `node_modules`（168+ 包）。

> 本文件只描述本次真实执行过的命令与结果；引擎指标的机器生成版本见 [`engine-metrics.generated.md`](./engine-metrics.generated.md)（由 `src/engine/benchmark.test.ts` 运行时写出，可用 `npm run benchmark` 复现）。

## 1. 自动化测试

命令：`npm test`（等价 `vitest run`）

结果：**4 个测试文件、26 个用例全部通过**（退出码 0）：

```
✓ src/engine/engine.test.ts        (17 tests)
✓ src/engine/benchmark.test.ts     (2 tests)
✓ src/app/App.smoke.test.tsx       (4 tests)
✓ src/storage/db.test.ts           (3 tests)
Test Files  4 passed (4)
Tests       26 passed (26)
```

覆盖的题目规定点：

- 三种矩形模板（4/9/16）区域校验通过；能识别未分配、区格数错误、不连通；接受自定义蛇形/L 形连通分区。
- 自带 4 盘完整解 `[1234,3412,2143,4321]` 合法；删 `(0,0)=1` 后 `solvePuzzle` 返回 `unique` 且解逐格等于规范解。
- 空 4 盘返回 `multi`，两份完成盘均通过 `isCompleteValid`，差异格为索引 `[8,10,12,14]`；分支尝试 20、最大深度 16。
- 同行 `(0,0)/(0,1)` 双 1：`findDirectConflicts` 报 row0 digit1 冲突（cells [0,1]）且同 2×2 区域也冲突；求解返回 `unsat / direct-conflict`。
- 无直接重复无解盘 `[0,0,3,0, 0,3,0,0, 0,0,4,2, 0,1,0,3]`：冲突数 0，求解 `unsat`（预处理后区域数字约束列规模为 0 的矛盾）。
- 分支型无解盘 `[0,0,0,4, 0,4,0,3, 0,1,0,0, 4,3,0,1]`：冲突数 0，求解 `unsat`，`branches >= 4`（实测 5），验证失败分支回滚与穷尽。
- 经典 30 线索 9 盘：`unique`，解逐格等于已知经典解；统计 324 约束 / 729 选项 / 2916 关联边；分支 51、最大深度 51（无回溯一次走通）。
- 只缺 10 格 16 盘：`unique`，解等于块公式生成的 `FULL_16_SOLUTION`；1024/4096/16384 节点与边；`maxDepth=10`、`cellDomainSum=10`、`cellDomainMin=1`。
- 自定义区域贯穿求解：手绘非矩形分区下，空盘首解通过该区域合法性校验；删一格后在同一自定义区域下唯一还原。
- 候选追溯：规范 4 盘 `(0,0)` 域恰为 `[1]`；追 digit 2 得到 `(0,1)` 给定同行排除；digit 1 无排除者；来源可区分 given/entry/trial。
- 试算回滚纯逻辑：试算栈造成的临时排除仅包含“原可行、被试算新排除”的笔记（如 `(0,2)` 的笔记 2 被 `(0,1)=2` 临时排除）；清空栈后临时排除 Map 为空且用户笔记原样；同格多层以栈顶为准、逐层弹出正确恢复。
- IndexedDB（fake-indexeddb）：内置 6 题写入读回、进度按 puzzleId 存取/删除、通用 meta 与 `newId`。
- React 冒烟（jsdom + Testing Library，真实渲染 `<App/>` 与 IndexedDB 种子）：
  1. teacher 一键登录 → 题册出现 6 个内置题 → 打开规范 4 盘 → 16 格渲染 → 点数字键 1 写入 `[data-cell="0"]`（`is-player`）→ 求解出现“唯一解”徽章与统计行；
  2. 打开同行双 1 样例 → 出现“发现 2 处直接冲突”横幅且存在 `.cell.is-conflict`；
  3. student 登录 → 题卡“编辑”按钮 `disabled`，“试玩”可用；
  4. 空 4 盘求解 → “至少两解”徽章、默认 `.cell.is-diff` 差异高亮、解 A/解 B 按钮存在。

## 2. 类型检查与生产构建

命令：`npm run build`（= `tsc --noEmit && vite build`）

结果：**退出码 0**。

```
✓ 51 modules transformed.
dist/index.html                   0.42 kB │ gzip:  0.33 kB
dist/assets/index-ifBx2vrx.css   23.75 kB │ gzip:  5.74 kB
dist/assets/index-DYMuBzIl.js   190.86 kB │ gzip: 64.22 kB
✓ built in 857ms
```

`tsc --noEmit` 对 `src` 全部代码（含测试与冒烟）零错误。

## 3. 预览服务 HTTP 冒烟

命令：`./node_modules/.bin/vite preview --host 0.0.0.0 --port 4173` + `curl`

结果：

```
index:200
<title>数独编辑与解题台 · Sudoku Workbench</title>
asset=/assets/index-DYMuBzIl.js
js:200 size=194959
spa-fallback:/some/route -> 200
```

## 4. 引擎基准实测

命令：`npm run benchmark`（或随 `npm test` 中 `benchmark.test.ts` 自动执行并落盘）

产物：`docs/engine-metrics.generated.md`、`docs/engine-metrics.generated.json`。本次实测汇总（数值随机器有毫秒级波动，结构计数与分支数确定性一致）：

| 盘面 | 状态 | 约束/选项/关联边 | 格域总和/最小 | 预处理删关联 | 搜索删关联 | 分支尝试 | 搜索状态 | 最大深度 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 空 4 | multi（2 份，差异 [8,10,12,14]） | 64 / 64 / 256 | 64 / 4 | 0 | 210 | 20 | 21 | 16 |
| 少线索 9（30 线索） | unique（匹配经典解） | 324 / 729 / 2916 | 153 / 1 | 1728 | 459 | 51 | 52 | 51 |
| 近满 16（246 线索，缺 10） | unique（匹配生成盘） | 1024 / 4096 / 16384 | 10 / 1 | 12258 | 30 | 10 | 11 | 10 |

## 5. Docker 配置

已交付 `Dockerfile`（node:22-bookworm-slim 多阶段 → nginx:1.27-alpine）、`docker-compose.yml`（宿主 8080 → 容器 80）、`nginx.conf`（SPA 回退/gzip/缓存）、`.dockerignore`。

**限制（如实说明）**：本任务容器内没有 `docker` CLI 与 Docker 守护进程（`docker info` 不可用、`which docker` 为空），因此未能在此环境实际 `docker compose build/up`。Dockerfile 中构建步骤等价于已验证的 `npm ci`（存在 `package-lock.json`）+ `npm run build`（已通过）；运行时为纯静态文件 + nginx 配置，且已用 `vite preview` 验证静态托管与 SPA 回退。在具备 Docker 的环境执行 `docker compose up --build` 即可一键启动。

## 6. 未做的验证

- 未在真实桌面浏览器中人工点击/截图（容器无 Chromium/Playwright）；浏览器行为由 jsdom + Testing Library 的组件冒烟覆盖，样式与打印 CSS 未经可视化确认。
- 未连接 PostgreSQL/Redis（本项目为纯前端 + IndexedDB，不需要）。
