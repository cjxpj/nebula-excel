# Excel表格

纯词库实现的 CSV / XLSX 读写库：读取电子表格为 JSON 对象数组，把 JSON 数据写入 xlsx / csv，支持追加行、工作表列表、日期识别与 CSV 公式注入防护。

- 版本：1.0.1
- 地址：`github.com/cjxpj/nebula-excel`

## 引入

```n
$引入 Excel表格$

[f]main
数据:$Excel表格.读取 表格.xlsx$
每:$Excel表格.工作表列表 工作簿.xlsx$
```

## 能力边界

- 支持读取：CSV（UTF-8 / UTF-8 BOM / GBK / GB18030）与 XLSX 的单元格文本、数字、布尔、公式缓存值、多工作表、sharedStrings（含富文本）、日期格式（按 styles 识别，可关闭）。
- 支持写入：CSV 与最小可用 XLSX（inlineStr / 数字 / 布尔 / 日期列），不写样式、公式、合并单元格、图表、宏。
- 读取复杂文件时会忽略样式、合并单元格、条件格式、图片与公式本身（公式只取缓存值）。
- 详见库文档：`管理面板/文档/`。
