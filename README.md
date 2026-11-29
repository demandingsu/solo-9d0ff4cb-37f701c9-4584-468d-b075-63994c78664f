# 巡展装箱管理系统

Flask + SQLite 的巡展装箱登记工具：馆员登记内/外箱、录入内箱展品与封条号、
把封好的内箱装入敞开的外箱、核对清单后填外封条号封箱，历史封条号可回查当时清单。

外箱从低温库运到展厅后，可在外箱详情页为本轮封箱登记允许的最大箱内外温差，
并按实测时刻录入箱内温度/室温；开箱时按本轮已入库读数判定回温是否达标，
不达标则提示原因并保持封箱。未登记回温的箱照常开。

## 启动（Docker Compose）

```bash
docker compose up --build
```

浏览器打开 http://localhost:5000 。数据存在命名卷 `packdata` 里（容器内 `/data/app.db`）。

## 本地开发

```bash
pip install -r requirements.txt
python app/app.py          # 默认 5000 端口，DB_PATH 环境变量可指定数据库路径
```

## 自测

```bash
pip install requests
python tests/test_flows.py   # 端到端跑 48 项关键流程校验（含并发竞态、回温判定）
```

## 业务规则实现要点

| 规则 | 实现 |
| --- | --- |
| 内箱封好才能装外箱 | 装入前校验内箱 `status='sealed'` |
| 两只外箱都开着才可移装 | 移装事务内同时校验源、目标箱 `status='open'` |
| 内箱取出后才可拆封 | 拆封前校验 `outer_box_id IS NULL` |
| 封箱/移装并发时内箱只归一箱 | 所有"检查+写入"包在 `BEGIN IMMEDIATE` 事务里串行化；移装用 `UPDATE ... WHERE outer_box_id=?` 原子占位 |
| 移装失败不改归属 | 占位更新 `rowcount=0` 即回滚，归属字段不动 |
| 本箱清单变动退回重核 | 封箱页渲染时给清单摘要哈希，提交时事务内重算比对，不符即拒 |
| 别箱变动不影响封箱 | 哈希只含本箱清单（内箱号+内封条号+展品） |
| 开箱保留内箱封条 | 开箱只更新外箱状态，内箱记录不动 |
| 旧外封条号回查清单 | 每次封箱在 `outer_seals` 存清单 JSON 快照，按封条号查询 |
| 本轮允许温差登记 | 存在当轮 `outer_seals.max_delta`；未登记（NULL）的箱开箱不做回温校验，照常开 |
| 读数按轮次收录 | 读数挂在入库时在封的轮次（`warming_readings.seal_id`）上；开箱后该轮停止收录，再次封箱只看新一轮读数 |
| 回温开箱判定 | 提交开箱时按本轮已入库读数现算：从最新一笔往前，连续达标（温差≤允许值）且相邻间隔≤15 分钟的读数须覆盖≥30 分钟，且末次采样距开箱≤15 分钟 |
| 补录/断测打断连续达标 | 判定按实测时刻排序，事后补录的超限读数落在窗口内、或相邻采样间隔超 15 分钟，都会截断连续区间 |
| 条件不足保持封箱 | 判定在 `BEGIN IMMEDIATE` 事务内与开箱写入串行化，不满足则提示具体原因、状态不变 |

## 目录

```
app/app.py            Flask 应用（路由 + 事务逻辑）
app/templates/        页面模板
app/static/style.css  样式
tests/test_flows.py   端到端自测
Dockerfile / docker-compose.yml
```
