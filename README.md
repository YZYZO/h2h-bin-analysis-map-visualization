# H2H Bin 文件分析与地图可视化

这个仓库包含一个小型 Boston 道路网络样例、原生 H2H（Hub-to-Hub / Hub Label）最短路索引、解码后的索引产物，以及一个用于查看 GraphML 路网和 H2H 标签的独立交互式 HTML 可视化页面。

项目的主要目标是把二进制 H2H 索引和底层 GraphML 道路网络放在同一个可视化界面中，方便检查索引结构、节点映射、标签和查询结果。

## 内容说明

数据目录使用图签名命名：

`dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661/`

主要文件：

| 文件 | 说明 |
| --- | --- |
| `visualize_graphml_interactive.py` | 根据 GraphML 和可选 H2H 产物生成独立交互式 HTML 查看器。 |
| `small_boston.graphml` | OSMnx GraphML 道路网络样例。 |
| `small_boston_interactive.html` | 已生成的交互式可视化页面。 |
| `111small_boston_interactive.html` | 另一份已生成的 HTML 可视化页面副本。 |
| `index.bin` | 原生二进制 H2H 索引文件。 |
| `index_decoded.json` | `index.bin` 的解码结果，包含格式元数据和标签统计信息。 |
| `index_labels.tsv` | 展平后的 H2H in/out 标签表。 |
| `edges.tsv` | 构建 H2H 索引用的边列表和权重。 |
| `nodes.json` | 外部 H2H 节点编号映射。 |
| `meta.json` | H2H 构建元数据。 |
| `build.log` | 原生 H2H 构建命令和输出日志。 |

临时 `*.tmp` 文件已通过 Git 忽略。

## 数据摘要

当前包含的 H2H 索引构建信息如下：

| 字段 | 值 |
| --- | --- |
| 后端 | `native_h2h` |
| 图签名 | `dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661` |
| 节点数 | 42 |
| 边数 | 74 |
| 是否有向 | true |
| 排序方式 | `degree` |
| 二进制格式标识 | `H2HIDX1` |
| 二进制格式版本 | 1 |
| 标签总数 | 492 |
| 平均 out-label 大小 | 5.619 |
| 平均 in-label 大小 | 6.095 |

## 快速开始

可以直接用浏览器打开已有可视化页面：

```text
dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661/small_boston_interactive.html
```

生成后的 HTML 文件不需要本地 Web 服务器。

使用默认内置文件重新生成可视化页面：

```powershell
python .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\visualize_graphml_interactive.py
```

重新生成并自动用默认浏览器打开：

```powershell
python .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\visualize_graphml_interactive.py --open
```

## 脚本用法

```powershell
python .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\visualize_graphml_interactive.py `
  --graphml .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\small_boston.graphml `
  --output .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\small_boston_interactive.html `
  --h2h-index .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\index_decoded.json `
  --h2h-edges .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\edges.tsv `
  --h2h-meta .\dc2d5268f59b1437b70ff3c83500aee6e19264abc41a71f698c60c4562e1a661\meta.json
```

常用参数：

| 参数 | 说明 |
| --- | --- |
| `--graphml` | 输入 GraphML 文件路径。 |
| `--output` | 输出 HTML 文件路径。 |
| `--weight-attr` | 要显示的边权重。使用 `haversine` 表示按端点经纬度计算距离，也可以指定 GraphML 边属性。 |
| `--h2h-index` | 解码后的原生 H2H 索引 JSON。 |
| `--h2h-edges` | 原生 H2H 边 TSV。 |
| `--h2h-meta` | 原生 H2H 元数据 JSON。 |
| `--no-h2h` | 生成不包含 H2H 叠加层数据的查看器。 |
| `--open` | 生成后用默认浏览器打开 HTML。 |

## 可视化功能

生成的 HTML 查看器包含以下功能：

- 使用 SVG 渲染 GraphML 道路网络。
- 鼠标悬停查看节点和边的详细信息。
- 当 GraphML 图为有向图时显示边方向。
- 显示 H2H 节点映射和索引叠加层。
- 检查 H2H 边。
- 通过解码标签执行 H2H 源点到目标点查询。
- 支持粘贴节点序列并显示序列标签。

生成后的页面是自包含文件。查看页面时不需要 Python、网络访问或本地服务器。

## 运行要求

重新生成 HTML 查看器需要 Python 3。脚本只使用 Python 标准库。

已有的预生成 HTML 文件可以直接打开，不需要安装 Python。
