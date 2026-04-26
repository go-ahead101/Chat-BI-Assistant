# ChatBI 股票查询助手

基于 **通义千问（Qwen Agent）** 的自然语言股票数据助手：用户用中文提问，模型生成 SQL 查询 MySQL 中的 `stock_price` 表，并将查询结果以 **Markdown 表格** 和 **自动生成的柱状图** 返回；支持 **Web 图形界面** 与 **终端交互** 两种使用方式。

---

## 功能概览

- 自然语言转 SQL，对股票历史价量数据进行查询与简单分析
- `exc_sql` 工具：执行 SQL、前 10 行表格 Markdown、自动调用 Matplotlib 生成堆积柱状图并保存到 `image_show/`
- 系统提示中约束模型：**完整输出**工具返回的表格与图片 Markdown，避免只给文字摘要
- 默认用 **WebUI** 启动，内置若干示例追问（如贵州茅台收盘价走势等）

---

## 主要文件说明

| 文件 | 说明 |
| --- | --- |
| `stock_query_assistant.py` | 主程序：助手配置、`exc_sql` 工具、图表生成、Web/终端入口 |
| `stock_query_assistant-2.py` ~ `-5.py`、`-4.py` | 同系列迭代版本，可做对比参考 |
| `stock_data.py` | 使用 Tushare 拉取多只股票日线，导出 `stock_history_data.xlsx` |
| `stock_history_data.sql` | 与课程一致的建表/数据 SQL 参考 |
| `assistant_ticket_bot-3.py` | 与工单/场景相关的另一助手示例 |
| `faq.txt` | 常见问题等文本资源 |
| `requirements.txt` | 数据脚本依赖（见下文「依赖安装」） |

运行主程序时会在项目目录下创建 **`image_show/`**，用于存放查询生成的 PNG 图。

---

## 环境要求

- Python 3.8+（建议 3.9+）
- 可访问 **阿里云通义** API（`dashscope`）
- 可访问 `exc_sql` 中配置的 **MySQL** 实例，且存在 `stock` 库及 `stock_price` 表（字段与主程序里 `system_prompt` 中 DDL 一致）

主程序还依赖（若环境中未装需自行安装）例如：

- `qwen-agent`
- `dashscope`
- `pandas`, `sqlalchemy`, `mysql-connector-python`（或 `mysqlclient`，与 `create_engine` 的驱动一致）
- `matplotlib`, `numpy`

`requirements.txt` 当前主要为 **`stock_data.py`** 服务：

```text
tushare>=1.2.89
pandas>=1.3.0
openpyxl>=3.0.7
```

拉取 Tushare 数据前请执行 `pip install -r requirements.txt`，并按 Tushare 官方说明设置 Token。

---

## 配置说明

1. **通义 API Key**  
   在运行环境中设置 `DASHSCOPE_API_KEY`（与 `dashscope` / Qwen Agent 要求一致），或在本地按框架文档方式配置。

2. **MySQL 连接**  
   数据库地址、库名、账号密码写在 `stock_query_assistant.py` 的 `ExcSQLTool.call` 中。若用于自己环境，请改为你的主机与凭据，**不要将真实密码提交到公开仓库**。

3. **中文字体（图表）**  
   程序通过 `plt.rcParams['font.sans-serif']` 尝试使用黑体/微软雅黑等。若系统无相应字体，图表中文可能显示为方框，可安装字体或改成本机已有中文字体。

4. **Tushare**  
   `stock_data.py` 内 `ts.set_token(...)` 需替换为你自己的 [Tushare](https://tushare.pro/) Token。

---

## 数据准备

- **从行情拉取 Excel**：配置好 Tushare 后运行 `python stock_data.py`，生成 `stock_history_data.xlsx`，再按课程或自建流程导入 MySQL。  
- **SQL 导入**：参考根目录下 `stock_history_data.sql` 在目标库中建表与灌数。  
- 表 `stock_price` 需包含 `stock_name`, `ts_code`, `trade_date`, `open`, `high`, `low`, `close`, `vol`, `amount` 等字段（与主程序中 DDL 说明一致）。

---

## 运行方式

在项目根目录下：

```bash
# 安装主程序与数据脚本可能用到的依赖后
python stock_query_assistant.py
```

- 主程序 `if __name__ == '__main__':` 中默认调用 **`app_gui()`**，会启动 Qwen Agent 的 **Web 界面**。  
- 若需 **终端 TUI**，在 `stock_query_assistant.py` 末尾改为调用 `app_tui()` 即可。

Web 端启动后，按控制台提示的地址在浏览器中打开，即可用自然语言提问。

---

## 注意事项

- 查询仅展示结果前 10 行（`df.head(10)`），大结果集时需注意实际分析范围。  
- 图表逻辑 `generate_chart_png` 会按首列、类型等做透视或堆积柱状图，**复杂多列结果**可能需要自行调整 SQL 或图表函数以符合预期。  
- `stock_query_assistant.py` 中 LLM 配置为 `qwen-turbo-2025-04-28`，若该模型名在你账号或区域下不可用，请按官方说明替换为当前可用的模型名。

---

## 许可证与来源

本目录为课程「**交互式 BI 报表**」中的 **完成参考** 案例，便于对照实现 ChatBI 类助手；使用第三方 API 与数据时请遵守其服务条款。
