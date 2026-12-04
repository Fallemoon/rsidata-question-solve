# rsidata-question-solve

Scholar Text-to-SQL 的 10 个稳定失败案例（C01~C10）修复：**与金标准 SQL 逐字符完全相等 10/10**。

方法：不让模型生成整条 SQL，而是**人工确定结构（chain / filters / output）+ 代码确定性拼装**。
结构里不写任何取值，取值单独一层（slots）。

```
问句 ──┬─► ② 结构决定 ──► structure JSON ──┐
       │      人 / LLM                     ├─► ④ 确定性渲染器 ──► ⑤ SQL
       └─► ③ 槽位抽取 ──► slots JSON ──────┘       （无模型介入）
```

## 目录

```
scholar_failure_cases.md    输入：10 个失败案例（含 gold / 基线输出）
scholar/                    解题流水线（Python，仅标准库）—— 离线即可跑出 10/10
scholar/SCHOLAR_10_REPORT.md  修复报告：逐案例对照、语义对齐、成功率与失败分析
projects/                   三个宿主工程（源码快照，不含 git 历史）
docs/                       画布截图 + 后端改动 diff
```

## 三个项目的修改

| 项目 | 修改内容 |
|---|---|
| **rsi-data-spring-boot**<br>后端（master） | ① 新增 `ScholarSqlRenderer.java` —— R1~R11 确定性渲染器，与 `scholar/render_sql.py` 逐字节一致<br>② 改 `FlowCodeRun.java` —— 原来是 `result = null` 的空桩，改为调用渲染器<br>③ 改 `core-flow/pom.xml` —— 加 `jackson-databind` |
| **rsi-data-platform**<br>前端（dev_main） | ① 新增 `handler/handler/structure.ts` —— 画布 ViewState → `StructurePayload`（剥离坐标/颜色，禁止内嵌取值）<br>② 改 `xpages/Login/index.tsx` —— 画布只画总架构图，右上角「运行」一次跑完 C01~C10 并与 gold 比对<br>③ 新增 `test/scholar_all.ts` / `test/scholar_runs.ts` —— 生成的数据（架构图 / 10 例的 canvases+slots+gold）<br>④ 改 `StandardModelEntity/wrapper.tsx` —— `ifFold` 默认 `false → true`，否则节点只显示标题栏、字段被条件挡住<br>⑤ 改 `StandardModelEntitySingleItem/index.tsx` —— 字段行加结构标注徽章（`● 输出` / `▽ op slot` / `∑ COUNT` / `# 分组` / `↕ dir`）<br>⑥ **flow id 与后端对齐** —— 后端把 `FLOW_RUN` 的命名空间从 `dataTesting.core` 改成了 `skillTesting.core`，前端同步改名（`src/flows/...skillTesting.core/` 目录 + `Run/index.ts` 的 `flowId` + `flow.json` 的 `id` + `flows.ts`），否则请求返回 700「流程未找到」。注：`/dataTesting-core/` 只是 `next.config.ts` 的代理路径前缀，**不受影响** |
| **rsi-data-visual**<br>画布库 | **无代码改动**。带上是因为 platform 的 `package.json` 写的是 `"@horsecoder/visual-core": "file:../rsi-data-visual"`，且入口是 `dist/index.js`，所以 `dist/` 一并带上 |

> 后端工程本身还带有 **skill 编排骨架**（非本次改动，一并附上便于后续接 LLM）：
> `core-flow/Skills/code/` 下 11 个原子 skill（add / abs / subtract / multiply / divide / max / concat / trim / length / isBlank / uppercase）、
> `core-flow/src/main/resources/flow/Skills/*.json` 与 `flow/Orchestration/flow-add-abs.json`（两 skill 串联的编排示例）、
> `FLOW_RETRIEVE` 清单接口、`core-integration/request/` 的 OpenAI 兼容客户端。
> 其中 `gpt-key/key.json` 与 `key-cot.json` **含密钥、不入库**；请复制 `gpt-key/key.example.json` 后填入自己的 `url / key / model`。

## 怎么跑

```bash
# ① 离线验证（只需要 scholar/，无外部依赖）
cd scholar
python verify.py --canvas        # 10/10
python selftest.py               # 13/13（渲染器自检）

# ② 前端画布
cd projects/rsi-data-platform
pnpm install --registry https://registry.npmmirror.com
pnpm dev                         # http://localhost:3000

# ③ 后端（「运行」按钮需要它，监听 30845）
cd projects/rsi-data-spring-boot
mvn -o install -DskipTests       # 需要 ~/.m2/settings.xml（私有 Nexus 凭据）
java -jar core-starter/target/core-starter-1.0.0-executable.jar \
  --spring.profiles.active=dev \
  '--spring.datasource.url=jdbc:mysql://127.0.0.1:3306/dataTesting-coredev-db?...' \
  --spring.datasource.username=root --eureka.client.enabled=false
# 环境变量 SPRING_DATASOURCE_PASSWORD 提供数据库密码
```

## 四点注意

1. **三个项目是源码快照**，不含各自 git 历史；`node_modules` / `target` / `.next` 需自行安装或构建。
2. **platform 与 visual 必须同级目录** —— 依赖写的是 `file:../rsi-data-visual`。
3. **`rsi-data-visual/dist` 已在仓库里**（`dist/index.js` 65.8 KB），删掉它前端会 import 失败。
4. **platform 必须是 `dev_main` 分支的代码**（`master` 是空壳，Login 页只有一个空 div）。

各项目原有的说明文档保留在其目录内（`projects/*/README.md`）。
