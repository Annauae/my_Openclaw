# Excel 

### 介绍：

这是一个全功能的 Excel 文件处理工具，支持读取、写入、编辑、格式化和导出。

### 功能：

| 类别 | 功能 |
| --- | --- |
| **读取** | 查看文件信息、读取数据、读取单元格 |
| **创建** | 新建工作簿、从 CSV/JSON 导入 |
| **编辑** | 修改单元格、查找替换、插入行列 |
| **管理** | 添加/重命名/删除工作表、复制工作表 |
| **格式化** | 字体、颜色、边框、对齐、冻结窗格 |
| **导出** | 转 CSV、JSON、Markdown |

### 使用：

#### 下载

```markdown
#bash
calwhub install excel
```

或者下载技能文件，解压后上传到 /root/.openclaw/workspace/skills/ 文件夹目录下。

#### 依赖

```plaintext
#openpyxl
pip install openpyxl
```

openpyxl 是一个 Python 库，专门用于读写 Excel 文件（.xlsx 格式）。

主要功能：

*   读取/写入 Excel 数据
    
*   创建/复制/删除工作表
    
*   设置单元格格式（字体、颜色、边框等）
    
*   插入公式
    
*   合并/拆分单元格
    
*   调整行高列宽
    
*   冻结窗格
    
*   图表（基础）
    

官网：[https://openpyxl.readthedocs.io/](https://openpyxl.readthedocs.io/)

#### 创建、写入

##### 发送请求

用户在会话中发送：

会话：_“我需要你创建一个excel，将该技能所有的功能写入到这个表格中，表格需美观整洁，高可阅读性”_

##### 效果：

附件：《Excel-技能功能详解.xlsx》（见原钉钉文档，未包含在本仓库）

##### 过程

生成过程如下图：

![4730c4e3-2e3c-4e28-8a7a-a2d8e4c3ec2e.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/aef0554c-b500-4a47-9928-2506f04c5797.png)

#### 其他功能（复制工作表、修改背景色、合并拆分、插入行、修改边框、修改行高等）：

会话：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/582ab5da-8e99-4cfb-ad84-21241006fced.png)

##### 执行结果：

按照要求生成md和csv文件：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/f2875e76-5e16-453f-b2f9-fc5bd754afbb.png)

xlsx修改结果：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/ee44d8b9-c32c-4cef-8e0c-4528f7d079f3.png)

可见与要求有部分出入，如进行了未指示的将第一行取消合并，插入行从第三行下方变成第三行上方，其他需求均正确执行。

csv文件：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/7a3a651e-be6e-49a0-820a-e480bd4dce7d.png)

md文件：

![image.png](https://alidocs.oss-cn-zhangjiakou.aliyuncs.com/res/J9LnW6j2Zz4m8lvD/img/15d0506a-ff08-49b3-abf0-15f1c779906d.png)

##### 执行过程：

附件：《excel执行过程.mp4》（见原钉钉文档，未包含在本仓库）

### 文件分析

```plaintext
~/.openclaw/workspace/skills/excel/
├── SKILL.md              # 主技能文档 (9KB)
├── excel.py              # 核心处理脚本 (34KB)
├── _meta.json           # 元信息
└── scripts/             # 脚本目录（空）
```

#### skill.md：

```markdown
---
name: excel
description: Read, write, edit, and format Excel files (.xlsx). Create spreadsheets, manipulate data, apply formatting, manage sheets, merge cells, find/replace, and export to CSV/JSON/Markdown. Use for any Excel file manipulation task.
metadata: {"clawdbot":{"emoji":"📊","requires":{"bins":["python3"],"pip":["openpyxl"]}}}
---

# Excel

Comprehensive Excel file manipulation - read, write, edit, format, and export.

## Setup

```bash
pip install openpyxl

# Or use uv (recommended)
uv run --with openpyxl python3 scripts/excel.py --help
```

## Quick Reference

```bash
cd skills/excel

# Get file info
python3 scripts/excel.py info report.xlsx

# Read entire sheet
python3 scripts/excel.py read report.xlsx
python3 scripts/excel.py read report.xlsx --format markdown
python3 scripts/excel.py read report.xlsx --sheet "Sales" --range A1:D10

# Read specific cell
python3 scripts/excel.py cell report.xlsx B5

# Create new workbook
python3 scripts/excel.py create output.xlsx
python3 scripts/excel.py create output.xlsx --sheets "Data,Summary,Charts"

# Write data
python3 scripts/excel.py write output.xlsx --data '[[1,2,3],[4,5,6]]'
python3 scripts/excel.py write output.xlsx --data '{"headers":["Name","Age"],"rows":[["Alice",30],["Bob",25]]}'

# Edit a cell
python3 scripts/excel.py edit report.xlsx A1 "New Value"
python3 scripts/excel.py edit report.xlsx B2 "SUM(A1:A10)" --formula

# Export
python3 scripts/excel.py to-csv report.xlsx output.csv
python3 scripts/excel.py to-json report.xlsx output.json
python3 scripts/excel.py to-markdown report.xlsx
```

## Commands

### Reading Data

**info** - Get workbook metadata
```bash
python3 scripts/excel.py info report.xlsx
# Returns: sheets, dimensions, row/column counts
```

**read** - Read sheet data
```bash
python3 scripts/excel.py read file.xlsx                     # JSON output
python3 scripts/excel.py read file.xlsx --format csv        # CSV output
python3 scripts/excel.py read file.xlsx --format markdown   # Markdown table
python3 scripts/excel.py read file.xlsx --sheet "Sheet2"    # Specific sheet
python3 scripts/excel.py read file.xlsx --range A1:D10      # Specific range
```

**cell** - Read a specific cell
```bash
python3 scripts/excel.py cell file.xlsx A1
python3 scripts/excel.py cell file.xlsx B5 --sheet "Data"
# Returns: value, formula (if any), data type, merge status
```

### Creating & Writing

**create** - Create new workbook
```bash
python3 scripts/excel.py create new.xlsx
python3 scripts/excel.py create new.xlsx --sheets "Sheet1,Sheet2,Summary"
```

**write** - Write data to cells
```bash
# 2D array
python3 scripts/excel.py write file.xlsx --data '[[1,2,3],[4,5,6]]'

# With headers
python3 scripts/excel.py write file.xlsx --data '{"headers":["A","B"],"rows":[[1,2],[3,4]]}'

# Start at specific cell
python3 scripts/excel.py write file.xlsx --data '[[1,2]]' --start C5

# Key-value pairs
python3 scripts/excel.py write file.xlsx --data '{"Name":"Alice","Age":30}'
```

**from-csv** - Create Excel from CSV
```bash
python3 scripts/excel.py from-csv data.csv output.xlsx
python3 scripts/excel.py from-csv data.csv output.xlsx --sheet "Imported"
```

**from-json** - Create Excel from JSON
```bash
python3 scripts/excel.py from-json data.json output.xlsx
# Supports: array of objects, array of arrays, headers+rows format
```

### Editing

**edit** - Edit a cell value or formula
```bash
python3 scripts/excel.py edit file.xlsx A1 "New Value"
python3 scripts/excel.py edit file.xlsx B2 100
python3 scripts/excel.py edit file.xlsx C3 "SUM(A1:B2)" --formula
python3 scripts/excel.py edit file.xlsx D4 "=VLOOKUP(A1,Data!A:B,2,FALSE)" --formula
```

**find** - Search for text
```bash
python3 scripts/excel.py find file.xlsx "search term"
python3 scripts/excel.py find file.xlsx "error" --sheet "Log"
# Returns: list of cells containing the text
```

**replace** - Find and replace
```bash
python3 scripts/excel.py replace file.xlsx "old" "new"
python3 scripts/excel.py replace file.xlsx "2024" "2025" --sheet "Dates"
```

### Sheet Management

**add-sheet** - Add a new sheet
```bash
python3 scripts/excel.py add-sheet file.xlsx "NewSheet"
python3 scripts/excel.py add-sheet file.xlsx "First" --position 0  # Insert at beginning
```

**rename-sheet** - Rename a sheet
```bash
python3 scripts/excel.py rename-sheet file.xlsx "Sheet1" "Data"
```

**delete-sheet** - Delete a sheet
```bash
python3 scripts/excel.py delete-sheet file.xlsx "OldSheet"
```

**copy-sheet** - Copy a sheet
```bash
python3 scripts/excel.py copy-sheet file.xlsx "Template" "January"
```

### Row & Column Operations

**insert-rows** - Insert rows
```bash
python3 scripts/excel.py insert-rows file.xlsx 5              # Insert 1 row at row 5
python3 scripts/excel.py insert-rows file.xlsx 5 --count 3    # Insert 3 rows
```

**insert-cols** - Insert columns
```bash
python3 scripts/excel.py insert-cols file.xlsx C              # Insert at column C
python3 scripts/excel.py insert-cols file.xlsx 3 --count 2    # Insert 2 cols at position 3
```

**delete-rows** - Delete rows
```bash
python3 scripts/excel.py delete-rows file.xlsx 5
python3 scripts/excel.py delete-rows file.xlsx 5 --count 3
```

**delete-cols** - Delete columns
```bash
python3 scripts/excel.py delete-cols file.xlsx C
python3 scripts/excel.py delete-cols file.xlsx B --count 2
```

### Cell Operations

**merge** - Merge cells
```bash
python3 scripts/excel.py merge file.xlsx A1:C1
python3 scripts/excel.py merge file.xlsx A1:A5 --sheet "Header"
```

**unmerge** - Unmerge cells
```bash
python3 scripts/excel.py unmerge file.xlsx A1:C1
```

### Formatting

**format** - Apply cell formatting
```bash
# Bold and italic
python3 scripts/excel.py format file.xlsx A1:D1 --bold --italic

# Font settings
python3 scripts/excel.py format file.xlsx A1:D1 --font-size 14 --font-color RED --font-name "Arial"

# Background color
python3 scripts/excel.py format file.xlsx A1:D1 --bg-color YELLOW

# Alignment
python3 scripts/excel.py format file.xlsx A:A --align center --valign top

# Text wrapping
python3 scripts/excel.py format file.xlsx B2:B100 --wrap

# Borders
python3 scripts/excel.py format file.xlsx A1:D10 --border thin
# Border styles: thin, medium, thick, double

# Combined
python3 scripts/excel.py format file.xlsx A1:D1 --bold --bg-color "#4472C4" --font-color WHITE --align center
```

**resize** - Resize rows and columns
```bash
python3 scripts/excel.py resize file.xlsx --row 1:30          # Row 1 height = 30
python3 scripts/excel.py resize file.xlsx --col A:20          # Column A width = 20
python3 scripts/excel.py resize file.xlsx --row 1:30 --col A:15 --col B:25
```

**freeze** - Freeze panes
```bash
python3 scripts/excel.py freeze file.xlsx A2    # Freeze row 1
python3 scripts/excel.py freeze file.xlsx B1    # Freeze column A
python3 scripts/excel.py freeze file.xlsx B2    # Freeze row 1 and column A
```

### Export

**to-csv** - Export to CSV
```bash
python3 scripts/excel.py to-csv file.xlsx output.csv
python3 scripts/excel.py to-csv file.xlsx data.csv --sheet "Data"
```

**to-json** - Export to JSON (first row as headers)
```bash
python3 scripts/excel.py to-json file.xlsx output.json
# Outputs: [{"Header1": "val1", "Header2": "val2"}, ...]
```

**to-markdown** - Export to markdown table
```bash
python3 scripts/excel.py to-markdown file.xlsx
python3 scripts/excel.py to-markdown file.xlsx --sheet "Summary"
```

## Colors

Named colors: `RED`, `GREEN`, `BLUE`, `YELLOW`, `WHITE`, `BLACK`, `GRAY`, `ORANGE`, `PURPLE`, `PINK`, `CYAN`

Hex colors: `#FF0000`, `#4472C4`, `00FF00` (with or without #)

## Common Workflows

### Create a report from data
```bash
# Create workbook with data
python3 scripts/excel.py from-json sales.json report.xlsx --sheet "Sales"

# Format headers
python3 scripts/excel.py format report.xlsx A1:E1 --bold --bg-color "#4472C4" --font-color WHITE

# Freeze header row
python3 scripts/excel.py freeze report.xlsx A2

# Resize columns
python3 scripts/excel.py resize report.xlsx --col A:15 --col B:25 --col C:12
```

### Update existing report
```bash
# Add new row
python3 scripts/excel.py insert-rows report.xlsx 2
python3 scripts/excel.py write report.xlsx --data '[["New Item", 100, 50]]' --start A2

# Update specific cell
python3 scripts/excel.py edit report.xlsx D10 "=SUM(D2:D9)" --formula

# Find and replace dates
python3 scripts/excel.py replace report.xlsx "2024" "2025"
```

### Extract data for analysis
```bash
# Read as JSON for processing
python3 scripts/excel.py read data.xlsx --format json > data.json

# Read specific range as markdown
python3 scripts/excel.py read data.xlsx --range A1:D20 --format markdown

# Export specific sheet to CSV
python3 scripts/excel.py to-csv data.xlsx --sheet "Raw Data" export.csv
```

## Output Format

All commands output JSON with `success: true/false`:

```json
{
  "success": true,
  "file": "report.xlsx",
  "sheet": "Sheet1",
  ...
}
```

Use `--format markdown` or `--format csv` with `read` command for alternative output.

```

#### excel.py

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Excel CLI - Comprehensive Excel file manipulation.

Read, write, edit, and format Excel files (.xlsx, .xls).

Usage:
    excel.py info <file>
    excel.py read <file> [--sheet NAME] [--range A1:B10] [--format json|csv|markdown]
    excel.py cell <file> <cell> [--sheet NAME]
    excel.py create <file> [--sheets NAME,NAME2]
    excel.py write <file> --data JSON [--sheet NAME] [--start A1]
    excel.py from-csv <csv_file> <excel_file> [--sheet NAME]
    excel.py from-json <json_file> <excel_file> [--sheet NAME]
    excel.py edit <file> <cell> <value> [--sheet NAME] [--formula]
    excel.py add-sheet <file> <name> [--position N]
    excel.py rename-sheet <file> <old_name> <new_name>
    excel.py delete-sheet <file> <name>
    excel.py copy-sheet <file> <source> <new_name>
    excel.py insert-rows <file> <row> [--count N] [--sheet NAME]
    excel.py insert-cols <file> <col> [--count N] [--sheet NAME]
    excel.py delete-rows <file> <row> [--count N] [--sheet NAME]
    excel.py delete-cols <file> <col> [--count N] [--sheet NAME]
    excel.py merge <file> <range> [--sheet NAME]
    excel.py unmerge <file> <range> [--sheet NAME]
    excel.py format <file> <range> [--sheet NAME] [options...]
    excel.py resize <file> [--row N:HEIGHT] [--col A:WIDTH] [--sheet NAME]
    excel.py freeze <file> <cell> [--sheet NAME]
    excel.py find <file> <text> [--sheet NAME]
    excel.py replace <file> <old> <new> [--sheet NAME]
    excel.py to-csv <file> <output> [--sheet NAME]
    excel.py to-json <file> <output> [--sheet NAME]
    excel.py to-markdown <file> [--sheet NAME]
"""

import argparse
import csv
import json
import os
import re
import sys
from pathlib import Path
from typing import Any, Optional, Union

try:
    from openpyxl import Workbook, load_workbook
    from openpyxl.utils import get_column_letter, column_index_from_string
    from openpyxl.utils.cell import coordinate_from_string
    from openpyxl.styles import Font, PatternFill, Border, Side, Alignment
    from openpyxl.styles.colors import Color
    OPENPYXL_AVAILABLE = True
except ImportError:
    OPENPYXL_AVAILABLE = False

try:
    import xlrd
    XLRD_AVAILABLE = True
except ImportError:
    XLRD_AVAILABLE = False


def require_openpyxl():
    if not OPENPYXL_AVAILABLE:
        print("Error: openpyxl required. Install with: pip install openpyxl", file=sys.stderr)
        sys.exit(1)


def ok(data: Any):
    """Output success JSON."""
    print(json.dumps({"success": True, **data}, indent=2, default=str))


def fail(message: str, details: Any = None):
    """Output error JSON."""
    result = {"success": False, "error": message}
    if details:
        result["details"] = details
    print(json.dumps(result, indent=2, default=str))
    sys.exit(1)


def parse_range(range_str: str) -> tuple:
    """Parse A1:B10 into ((1,1), (10,2))."""
    if ':' in range_str:
        start, end = range_str.upper().split(':')
    else:
        start = end = range_str.upper()
    
    start_col, start_row = coordinate_from_string(start)
    end_col, end_row = coordinate_from_string(end)
    
    return (
        (start_row, column_index_from_string(start_col)),
        (end_row, column_index_from_string(end_col))
    )


def cell_to_coords(cell: str) -> tuple:
    """Convert A1 to (row, col) tuple."""
    col_str, row = coordinate_from_string(cell.upper())
    return (row, column_index_from_string(col_str))


def coords_to_cell(row: int, col: int) -> str:
    """Convert (row, col) to A1 notation."""
    return f"{get_column_letter(col)}{row}"


def get_sheet(wb, sheet_name: Optional[str] = None):
    """Get worksheet by name or active sheet."""
    if sheet_name:
        if sheet_name not in wb.sheetnames:
            fail(f"Sheet '{sheet_name}' not found", {"available": wb.sheetnames})
        return wb[sheet_name]
    return wb.active


def read_sheet_data(ws, range_str: Optional[str] = None) -> list:
    """Read sheet data as list of lists."""
    if range_str:
        (start_row, start_col), (end_row, end_col) = parse_range(range_str)
        data = []
        for row in range(start_row, end_row + 1):
            row_data = []
            for col in range(start_col, end_col + 1):
                cell = ws.cell(row=row, column=col)
                row_data.append(cell.value)
            data.append(row_data)
        return data
    else:
        data = []
        for row in ws.iter_rows(values_only=True):
            data.append(list(row))
        return data


def data_to_markdown(data: list, headers: bool = True) -> str:
    """Convert data to markdown table."""
    if not data:
        return "*Empty*"
    
    # Calculate column widths
    widths = []
    for col_idx in range(len(data[0])):
        max_width = 3
        for row in data:
            if col_idx < len(row):
                val = str(row[col_idx]) if row[col_idx] is not None else ""
                max_width = max(max_width, len(val))
        widths.append(max_width)
    
    lines = []
    for i, row in enumerate(data):
        cells = []
        for j, val in enumerate(row):
            val_str = str(val) if val is not None else ""
            cells.append(val_str.ljust(widths[j]))
        lines.append("| " + " | ".join(cells) + " |")
        
        if i == 0 and headers:
            sep = ["-" * w for w in widths]
            lines.append("| " + " | ".join(sep) + " |")
    
    return "\n".join(lines)


def parse_color(color_str: str) -> str:
    """Parse color string to ARGB hex."""
    color_str = color_str.upper().strip()
    
    # Named colors
    colors = {
        "RED": "FFFF0000",
        "GREEN": "FF00FF00",
        "BLUE": "FF0000FF",
        "YELLOW": "FFFFFF00",
        "WHITE": "FFFFFFFF",
        "BLACK": "FF000000",
        "GRAY": "FF808080",
        "GREY": "FF808080",
        "ORANGE": "FFFFA500",
        "PURPLE": "FF800080",
        "PINK": "FFFFC0CB",
        "CYAN": "FF00FFFF",
    }
    
    if color_str in colors:
        return colors[color_str]
    
    # Hex color (with or without #)
    if color_str.startswith("#"):
        color_str = color_str[1:]
    
    if len(color_str) == 6:
        return "FF" + color_str
    elif len(color_str) == 8:
        return color_str
    
    return "FF000000"  # Default black


# ============================================================================
# Commands
# ============================================================================

def cmd_info(args):
    """Get workbook information."""
    require_openpyxl()
    
    try:
        wb = load_workbook(args.file, read_only=False, data_only=True)
    except Exception as e:
        fail(f"Failed to open file: {e}")
    
    sheets_info = []
    for name in wb.sheetnames:
        ws = wb[name]
        sheets_info.append({
            "name": name,
            "dimensions": ws.dimensions or "A1",
            "max_row": ws.max_row,
            "max_column": ws.max_column,
        })
    
    ok({
        "file": args.file,
        "sheets": sheets_info,
        "sheet_count": len(wb.sheetnames),
        "active_sheet": wb.active.title if wb.active else None,
    })
    wb.close()


def cmd_read(args):
    """Read sheet data."""
    require_openpyxl()
    
    try:
        wb = load_workbook(args.file, read_only=True, data_only=True)
    except Exception as e:
        fail(f"Failed to open file: {e}")
    
    ws = get_sheet(wb, args.sheet)
    data = read_sheet_data(ws, args.range)
    
    if args.format == "csv":
        import io
        output = io.StringIO()
        writer = csv.writer(output)
        for row in data:
            writer.writerow(row)
        print(output.getvalue())
    elif args.format == "markdown":
        print(data_to_markdown(data))
    else:  # json
        ok({
            "sheet": ws.title,
            "range": args.range or ws.dimensions,
            "rows": len(data),
            "columns": len(data[0]) if data else 0,
            "data": data,
        })
    
    wb.close()


def cmd_cell(args):
    """Read a specific cell."""
    require_openpyxl()
    
    try:
        wb = load_workbook(args.file, read_only=True, data_only=False)
    except Exception as e:
        fail(f"Failed to open file: {e}")
    
    ws = get_sheet(wb, args.sheet)
    cell = ws[args.cell.upper()]
    
    ok({
        "cell": args.cell.upper(),
        "value": cell.value,
        "formula": cell.value if isinstance(cell.value, str) and cell.value.startswith("=") else None,
        "data_type": cell.data_type,
        "is_merged": cell.coordinate in ws.merged_cells,
    })
    wb.close()


def cmd_create(args):
    """Create a new workbook."""
    require_openpyxl()
    
    wb = Workbook()
    
    if args.sheets:
        sheet_names = [s.strip() for s in args.sheets.split(",")]
        # Rename first sheet
        wb.active.title = sheet_names[0]
        # Add additional sheets
        for name in sheet_names[1:]:
            wb.create_sheet(title=name)
    
    try:
        wb.save(args.file)
    except Exception as e:
        fail(f"Failed to save file: {e}")
    
    ok({
        "file": args.file,
        "sheets": wb.sheetnames,
        "created": True,
    })


def cmd_write(args):
    """Write data to cells."""
    require_openpyxl()
    
    # Load or create workbook
    if os.path.exists(args.file):
        wb = load_workbook(args.file)
    else:
        wb = Workbook()
    
    ws = get_sheet(wb, args.sheet)
    
    # Parse data
    try:
        data = json.loads(args.data)
    except json.JSONDecodeError as e:
        fail(f"Invalid JSON data: {e}")
    
    # Parse start cell
    start_row, start_col = cell_to_coords(args.start)
    
    # Write data
    if isinstance(data, list):
        for i, row in enumerate(data):
            if isinstance(row, list):
                for j, val in enumerate(row):
                    ws.cell(row=start_row + i, column=start_col + j, value=val)
            else:
                ws.cell(row=start_row + i, column=start_col, value=row)
    elif isinstance(data, dict):
        # Write as key-value pairs or headers + rows
        if "headers" in data and "rows" in data:
            for j, header in enumerate(data["headers"]):
                ws.cell(row=start_row, column=start_col + j, value=header)
            for i, row in enumerate(data["rows"]):
                for j, val in enumerate(row):
                    ws.cell(row=start_row + 1 + i, column=start_col + j, value=val)
        else:
            for i, (key, val) in enumerate(data.items()):
                ws.cell(row=start_row + i, column=start_col, value=key)
                ws.cell(row=start_row + i, column=start_col + 1, value=val)
    else:
        ws.cell(row=start_row, column=start_col, value=data)
    
    wb.save(args.file)
    ok({
        "file": args.file,
        "sheet": ws.title,
        "start": args.start,
        "written": True,
    })


def cmd_from_csv(args):
    """Create Excel from CSV."""
    require_openpyxl()
    
    wb = Workbook()
    ws = wb.active
    if args.sheet:
        ws.title = args.sheet
    
    try:
        with open(args.csv_file, 'r', newline='', encoding='utf-8-sig') as f:
            reader = csv.reader(f)
            for row in reader:
                ws.append(row)
    except Exception as e:
        fail(f"Failed to read CSV: {e}")
    
    wb.save(args.excel_file)
    ok({
        "source": args.csv_file,
        "output": args.excel_file,
        "sheet": ws.title,
        "rows": ws.max_row,
    })


def cmd_from_json(args):
    """Create Excel from JSON."""
    require_openpyxl()
    
    try:
        with open(args.json_file, 'r') as f:
            data = json.load(f)
    except Exception as e:
        fail(f"Failed to read JSON: {e}")
    
    wb = Workbook()
    ws = wb.active
    if args.sheet:
        ws.title = args.sheet
    
    if isinstance(data, list):
        if data and isinstance(data[0], dict):
            # List of dicts - use keys as headers
            headers = list(data[0].keys())
            ws.append(headers)
            for item in data:
                ws.append([item.get(h) for h in headers])
        else:
            # List of lists or values
            for row in data:
                if isinstance(row, list):
                    ws.append(row)
                else:
                    ws.append([row])
    elif isinstance(data, dict):
        if "headers" in data and "rows" in data:
            ws.append(data["headers"])
            for row in data["rows"]:
                ws.append(row)
        else:
            for key, val in data.items():
                ws.append([key, val])
    
    wb.save(args.excel_file)
    ok({
        "source": args.json_file,
        "output": args.excel_file,
        "sheet": ws.title,
        "rows": ws.max_row,
    })


def cmd_edit(args):
    """Edit a cell value or formula."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    cell = ws[args.cell.upper()]
    old_value = cell.value
    
    # Set new value
    if args.formula:
        if not args.value.startswith("="):
            args.value = "=" + args.value
        cell.value = args.value
    else:
        # Try to convert to appropriate type
        try:
            if args.value.lower() in ('true', 'false'):
                cell.value = args.value.lower() == 'true'
            elif '.' in args.value:
                cell.value = float(args.value)
            else:
                cell.value = int(args.value)
        except ValueError:
            cell.value = args.value
    
    wb.save(args.file)
    ok({
        "cell": args.cell.upper(),
        "old_value": old_value,
        "new_value": cell.value,
        "is_formula": args.formula,
    })


def cmd_add_sheet(args):
    """Add a new sheet."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    
    if args.name in wb.sheetnames:
        fail(f"Sheet '{args.name}' already exists")
    
    if args.position is not None:
        wb.create_sheet(title=args.name, index=args.position)
    else:
        wb.create_sheet(title=args.name)
    
    wb.save(args.file)
    ok({
        "added": args.name,
        "sheets": wb.sheetnames,
    })


def cmd_rename_sheet(args):
    """Rename a sheet."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    
    if args.old_name not in wb.sheetnames:
        fail(f"Sheet '{args.old_name}' not found")
    
    if args.new_name in wb.sheetnames:
        fail(f"Sheet '{args.new_name}' already exists")
    
    wb[args.old_name].title = args.new_name
    wb.save(args.file)
    
    ok({
        "old_name": args.old_name,
        "new_name": args.new_name,
        "sheets": wb.sheetnames,
    })


def cmd_delete_sheet(args):
    """Delete a sheet."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    
    if args.name not in wb.sheetnames:
        fail(f"Sheet '{args.name}' not found")
    
    if len(wb.sheetnames) == 1:
        fail("Cannot delete the only sheet in workbook")
    
    del wb[args.name]
    wb.save(args.file)
    
    ok({
        "deleted": args.name,
        "sheets": wb.sheetnames,
    })


def cmd_copy_sheet(args):
    """Copy a sheet."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    
    if args.source not in wb.sheetnames:
        fail(f"Sheet '{args.source}' not found")
    
    if args.new_name in wb.sheetnames:
        fail(f"Sheet '{args.new_name}' already exists")
    
    source_ws = wb[args.source]
    new_ws = wb.copy_worksheet(source_ws)
    new_ws.title = args.new_name
    
    wb.save(args.file)
    ok({
        "source": args.source,
        "copy": args.new_name,
        "sheets": wb.sheetnames,
    })


def cmd_insert_rows(args):
    """Insert rows."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    ws.insert_rows(args.row, args.count)
    wb.save(args.file)
    
    ok({
        "inserted": "rows",
        "at": args.row,
        "count": args.count,
        "sheet": ws.title,
    })


def cmd_insert_cols(args):
    """Insert columns."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    # Convert column letter to number if needed
    col = args.col
    if isinstance(col, str) and col.isalpha():
        col = column_index_from_string(col.upper())
    
    ws.insert_cols(int(col), args.count)
    wb.save(args.file)
    
    ok({
        "inserted": "columns",
        "at": args.col,
        "count": args.count,
        "sheet": ws.title,
    })


def cmd_delete_rows(args):
    """Delete rows."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    ws.delete_rows(args.row, args.count)
    wb.save(args.file)
    
    ok({
        "deleted": "rows",
        "at": args.row,
        "count": args.count,
        "sheet": ws.title,
    })


def cmd_delete_cols(args):
    """Delete columns."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    col = args.col
    if isinstance(col, str) and col.isalpha():
        col = column_index_from_string(col.upper())
    
    ws.delete_cols(int(col), args.count)
    wb.save(args.file)
    
    ok({
        "deleted": "columns",
        "at": args.col,
        "count": args.count,
        "sheet": ws.title,
    })


def cmd_merge(args):
    """Merge cells."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    ws.merge_cells(args.range)
    wb.save(args.file)
    
    ok({
        "merged": args.range,
        "sheet": ws.title,
    })


def cmd_unmerge(args):
    """Unmerge cells."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    ws.unmerge_cells(args.range)
    wb.save(args.file)
    
    ok({
        "unmerged": args.range,
        "sheet": ws.title,
    })


def cmd_format(args):
    """Format cells."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    (start_row, start_col), (end_row, end_col) = parse_range(args.range)
    
    applied = []
    
    for row in range(start_row, end_row + 1):
        for col in range(start_col, end_col + 1):
            cell = ws.cell(row=row, column=col)
            
            # Font
            if args.bold is not None or args.italic is not None or args.font_size or args.font_color or args.font_name:
                current_font = cell.font
                cell.font = Font(
                    name=args.font_name or current_font.name,
                    size=args.font_size or current_font.size,
                    bold=args.bold if args.bold is not None else current_font.bold,
                    italic=args.italic if args.italic is not None else current_font.italic,
                    color=parse_color(args.font_color) if args.font_color else current_font.color,
                )
                applied.append("font")
            
            # Fill/background
            if args.bg_color:
                cell.fill = PatternFill(start_color=parse_color(args.bg_color),
                                         end_color=parse_color(args.bg_color),
                                         fill_type="solid")
                applied.append("background")
            
            # Alignment
            if args.align or args.valign or args.wrap:
                current_align = cell.alignment
                cell.alignment = Alignment(
                    horizontal=args.align or current_align.horizontal,
                    vertical=args.valign or current_align.vertical,
                    wrap_text=args.wrap if args.wrap is not None else current_align.wrap_text,
                )
                applied.append("alignment")
            
            # Border
            if args.border:
                side = Side(style=args.border, color="FF000000")
                cell.border = Border(left=side, right=side, top=side, bottom=side)
                applied.append("border")
    
    wb.save(args.file)
    ok({
        "range": args.range,
        "sheet": ws.title,
        "applied": list(set(applied)),
    })


def cmd_resize(args):
    """Resize rows/columns."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    resized = []
    
    if args.row:
        for spec in args.row:
            row_num, height = spec.split(':')
            ws.row_dimensions[int(row_num)].height = float(height)
            resized.append(f"row {row_num} = {height}")
    
    if args.col:
        for spec in args.col:
            col_letter, width = spec.split(':')
            ws.column_dimensions[col_letter.upper()].width = float(width)
            resized.append(f"col {col_letter} = {width}")
    
    wb.save(args.file)
    ok({
        "sheet": ws.title,
        "resized": resized,
    })


def cmd_freeze(args):
    """Freeze panes at cell."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    ws.freeze_panes = args.cell.upper()
    wb.save(args.file)
    
    ok({
        "sheet": ws.title,
        "frozen_at": args.cell.upper(),
    })


def cmd_find(args):
    """Find text in sheet."""
    require_openpyxl()
    
    wb = load_workbook(args.file, read_only=True, data_only=True)
    ws = get_sheet(wb, args.sheet)
    
    results = []
    search_lower = args.text.lower()
    
    for row in ws.iter_rows():
        for cell in row:
            if cell.value and search_lower in str(cell.value).lower():
                results.append({
                    "cell": cell.coordinate,
                    "value": cell.value,
                })
    
    ok({
        "search": args.text,
        "sheet": ws.title,
        "found": len(results),
        "results": results,
    })
    wb.close()


def cmd_replace(args):
    """Find and replace text."""
    require_openpyxl()
    
    wb = load_workbook(args.file)
    ws = get_sheet(wb, args.sheet)
    
    count = 0
    
    for row in ws.iter_rows():
        for cell in row:
            if cell.value and isinstance(cell.value, str) and args.old in cell.value:
                cell.value = cell.value.replace(args.old, args.new)
                count += 1
    
    wb.save(args.file)
    ok({
        "old": args.old,
        "new": args.new,
        "sheet": ws.title,
        "replaced": count,
    })


def cmd_to_csv(args):
    """Export sheet to CSV."""
    require_openpyxl()
    
    wb = load_workbook(args.file, read_only=True, data_only=True)
    ws = get_sheet(wb, args.sheet)
    
    with open(args.output, 'w', newline='', encoding='utf-8') as f:
        writer = csv.writer(f)
        for row in ws.iter_rows(values_only=True):
            writer.writerow(row)
    
    ok({
        "source": args.file,
        "sheet": ws.title,
        "output": args.output,
        "rows": ws.max_row,
    })
    wb.close()


def cmd_to_json(args):
    """Export sheet to JSON."""
    require_openpyxl()
    
    wb = load_workbook(args.file, read_only=True, data_only=True)
    ws = get_sheet(wb, args.sheet)
    
    data = []
    headers = None
    
    for i, row in enumerate(ws.iter_rows(values_only=True)):
        if i == 0:
            headers = list(row)
        else:
            row_dict = {}
            for j, val in enumerate(row):
                if j < len(headers) and headers[j]:
                    row_dict[headers[j]] = val
            data.append(row_dict)
    
    with open(args.output, 'w', encoding='utf-8') as f:
        json.dump(data, f, indent=2, default=str)
    
    ok({
        "source": args.file,
        "sheet": ws.title,
        "output": args.output,
        "rows": len(data),
    })
    wb.close()


def cmd_to_markdown(args):
    """Export sheet to markdown table."""
    require_openpyxl()
    
    wb = load_workbook(args.file, read_only=True, data_only=True)
    ws = get_sheet(wb, args.sheet)
    
    data = read_sheet_data(ws)
    print(data_to_markdown(data))
    wb.close()


def main():
    parser = argparse.ArgumentParser(
        description="Excel CLI - Read, write, edit, and format Excel files",
        formatter_class=argparse.RawDescriptionHelpFormatter,
    )
    subparsers = parser.add_subparsers(dest="command", help="Commands")
    
    # info
    p = subparsers.add_parser("info", help="Get workbook information")
    p.add_argument("file", help="Excel file path")
    
    # read
    p = subparsers.add_parser("read", help="Read sheet data")
    p.add_argument("file", help="Excel file path")
    p.add_argument("--sheet", "-s", help="Sheet name")
    p.add_argument("--range", "-r", help="Cell range (e.g., A1:D10)")
    p.add_argument("--format", "-f", choices=["json", "csv", "markdown"], default="json")
    
    # cell
    p = subparsers.add_parser("cell", help="Read a specific cell")
    p.add_argument("file", help="Excel file path")
    p.add_argument("cell", help="Cell reference (e.g., A1)")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # create
    p = subparsers.add_parser("create", help="Create new workbook")
    p.add_argument("file", help="Output file path")
    p.add_argument("--sheets", help="Comma-separated sheet names")
    
    # write
    p = subparsers.add_parser("write", help="Write data to cells")
    p.add_argument("file", help="Excel file path")
    p.add_argument("--data", "-d", required=True, help="JSON data to write")
    p.add_argument("--sheet", "-s", help="Sheet name")
    p.add_argument("--start", default="A1", help="Starting cell (default: A1)")
    
    # from-csv
    p = subparsers.add_parser("from-csv", help="Create Excel from CSV")
    p.add_argument("csv_file", help="Input CSV file")
    p.add_argument("excel_file", help="Output Excel file")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # from-json
    p = subparsers.add_parser("from-json", help="Create Excel from JSON")
    p.add_argument("json_file", help="Input JSON file")
    p.add_argument("excel_file", help="Output Excel file")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # edit
    p = subparsers.add_parser("edit", help="Edit a cell")
    p.add_argument("file", help="Excel file path")
    p.add_argument("cell", help="Cell reference")
    p.add_argument("value", help="New value")
    p.add_argument("--sheet", "-s", help="Sheet name")
    p.add_argument("--formula", "-F", action="store_true", help="Value is a formula")
    
    # add-sheet
    p = subparsers.add_parser("add-sheet", help="Add a new sheet")
    p.add_argument("file", help="Excel file path")
    p.add_argument("name", help="New sheet name")
    p.add_argument("--position", "-p", type=int, help="Position index")
    
    # rename-sheet
    p = subparsers.add_parser("rename-sheet", help="Rename a sheet")
    p.add_argument("file", help="Excel file path")
    p.add_argument("old_name", help="Current sheet name")
    p.add_argument("new_name", help="New sheet name")
    
    # delete-sheet
    p = subparsers.add_parser("delete-sheet", help="Delete a sheet")
    p.add_argument("file", help="Excel file path")
    p.add_argument("name", help="Sheet name to delete")
    
    # copy-sheet
    p = subparsers.add_parser("copy-sheet", help="Copy a sheet")
    p.add_argument("file", help="Excel file path")
    p.add_argument("source", help="Source sheet name")
    p.add_argument("new_name", help="New sheet name")
    
    # insert-rows
    p = subparsers.add_parser("insert-rows", help="Insert rows")
    p.add_argument("file", help="Excel file path")
    p.add_argument("row", type=int, help="Row number to insert at")
    p.add_argument("--count", "-n", type=int, default=1, help="Number of rows")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # insert-cols
    p = subparsers.add_parser("insert-cols", help="Insert columns")
    p.add_argument("file", help="Excel file path")
    p.add_argument("col", help="Column (letter or number) to insert at")
    p.add_argument("--count", "-n", type=int, default=1, help="Number of columns")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # delete-rows
    p = subparsers.add_parser("delete-rows", help="Delete rows")
    p.add_argument("file", help="Excel file path")
    p.add_argument("row", type=int, help="Starting row number")
    p.add_argument("--count", "-n", type=int, default=1, help="Number of rows")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # delete-cols
    p = subparsers.add_parser("delete-cols", help="Delete columns")
    p.add_argument("file", help="Excel file path")
    p.add_argument("col", help="Column (letter or number)")
    p.add_argument("--count", "-n", type=int, default=1, help="Number of columns")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # merge
    p = subparsers.add_parser("merge", help="Merge cells")
    p.add_argument("file", help="Excel file path")
    p.add_argument("range", help="Cell range to merge (e.g., A1:C1)")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # unmerge
    p = subparsers.add_parser("unmerge", help="Unmerge cells")
    p.add_argument("file", help="Excel file path")
    p.add_argument("range", help="Cell range to unmerge")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # format
    p = subparsers.add_parser("format", help="Format cells")
    p.add_argument("file", help="Excel file path")
    p.add_argument("range", help="Cell range to format")
    p.add_argument("--sheet", "-s", help="Sheet name")
    p.add_argument("--bold", "-b", action="store_true", default=None)
    p.add_argument("--no-bold", dest="bold", action="store_false")
    p.add_argument("--italic", "-i", action="store_true", default=None)
    p.add_argument("--no-italic", dest="italic", action="store_false")
    p.add_argument("--font-size", type=int, help="Font size")
    p.add_argument("--font-color", help="Font color (name or hex)")
    p.add_argument("--font-name", help="Font name")
    p.add_argument("--bg-color", help="Background color")
    p.add_argument("--align", choices=["left", "center", "right"])
    p.add_argument("--valign", choices=["top", "center", "bottom"])
    p.add_argument("--wrap", action="store_true", default=None)
    p.add_argument("--no-wrap", dest="wrap", action="store_false")
    p.add_argument("--border", choices=["thin", "medium", "thick", "double"])
    
    # resize
    p = subparsers.add_parser("resize", help="Resize rows/columns")
    p.add_argument("file", help="Excel file path")
    p.add_argument("--row", action="append", help="Row:height (e.g., 1:30)")
    p.add_argument("--col", action="append", help="Col:width (e.g., A:20)")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # freeze
    p = subparsers.add_parser("freeze", help="Freeze panes")
    p.add_argument("file", help="Excel file path")
    p.add_argument("cell", help="Cell to freeze at (e.g., A2 freezes row 1)")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # find
    p = subparsers.add_parser("find", help="Find text in sheet")
    p.add_argument("file", help="Excel file path")
    p.add_argument("text", help="Text to search for")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # replace
    p = subparsers.add_parser("replace", help="Find and replace text")
    p.add_argument("file", help="Excel file path")
    p.add_argument("old", help="Text to find")
    p.add_argument("new", help="Replacement text")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # to-csv
    p = subparsers.add_parser("to-csv", help="Export sheet to CSV")
    p.add_argument("file", help="Excel file path")
    p.add_argument("output", help="Output CSV file")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # to-json
    p = subparsers.add_parser("to-json", help="Export sheet to JSON")
    p.add_argument("file", help="Excel file path")
    p.add_argument("output", help="Output JSON file")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    # to-markdown
    p = subparsers.add_parser("to-markdown", help="Export sheet to markdown")
    p.add_argument("file", help="Excel file path")
    p.add_argument("--sheet", "-s", help="Sheet name")
    
    args = parser.parse_args()
    
    if not args.command:
        parser.print_help()
        sys.exit(1)
    
    commands = {
        "info": cmd_info,
        "read": cmd_read,
        "cell": cmd_cell,
        "create": cmd_create,
        "write": cmd_write,
        "from-csv": cmd_from_csv,
        "from-json": cmd_from_json,
        "edit": cmd_edit,
        "add-sheet": cmd_add_sheet,
        "rename-sheet": cmd_rename_sheet,
        "delete-sheet": cmd_delete_sheet,
        "copy-sheet": cmd_copy_sheet,
        "insert-rows": cmd_insert_rows,
        "insert-cols": cmd_insert_cols,
        "delete-rows": cmd_delete_rows,
        "delete-cols": cmd_delete_cols,
        "merge": cmd_merge,
        "unmerge": cmd_unmerge,
        "format": cmd_format,
        "resize": cmd_resize,
        "freeze": cmd_freeze,
        "find": cmd_find,
        "replace": cmd_replace,
        "to-csv": cmd_to_csv,
        "to-json": cmd_to_json,
        "to-markdown": cmd_to_markdown,
    }
    
    try:
        commands[args.command](args)
    except Exception as e:
        fail(str(e))


if __name__ == "__main__":
    main()

```

##### main函数（897-1116）：

*   parser = argparse.ArgumentParser（），创建总解析器
    
*   subparsers = parser.add\_subparsers(dest="command", help="Commands")：创建子命令处理器，关键参数 dest="command" 表示： 把用户输入的子命令名称，存储到 args.command 这个变量里 。
    
*   p = subparsers.add\_parser("info", ...)  告诉解析器：如果用户输入 "info"，就用这个 p 解析器来处理后续参数。p.add\_argument("file", ...) 告诉解析器："info" 后面必须跟一个文件名。
    
*   help 参数是用来 自动生成帮助文档 的。当你运行脚本时如果带上 --help 参数，或者输入了错误的命令， argparse 库就会自动把这些 help 里的文字打印出来，告诉用户怎么使用。
    
*   L1078：args = parser.parse\_args()：读取你通过命令行传入的参数，该命令行由openclaw产生，并由openclaw执行
    
*   解析完成后， args 对象里就有了所有需要的信息。代码随后通过一个字典进行函数映射（第 1084-1111 行）
    

##### 辅助工具函数：这些函数处理底层的 Excel 逻辑和数据转换：

*   坐标处理：
    
    *   parse\_range（83-96） : 将 Excel 范围字符串（如 "A1:B10"）解析为行/列索引元组。
        
    *   cell\_to\_coords / coords\_to\_cell （99-107）: 实现 "A1" 格式与 (row, col) 坐标的相互转换。
        
*   数据读取 :
    
    *   get\_sheet(110-116) : 智能获取工作表对象。如果未指定名称则返回当前活动表，指定了不存在的表则报错。
        
    *   read\_sheet\_data（119-135） : 核心读取逻辑，支持按范围读取或读取整个 Sheet。当传入参数range\_str时解析范围字符串为具体的行列索引并读取，否则读取整个sheet
        
*   格式转换 :
    
    *   data\_to\_markdown (138-165 )：计算每列的最大宽度以对齐表格，生成表头分隔线，并拼接成 Markdown 表格字符串。
        
    *   parse\_color (168-200)：支持预定义的颜色名称（如 "RED" , "BLUE" ）和十六进制颜色代码（如 "#FF0000" ）。将其转换为 openpyxl 需要的 ARGB 十六进制字符串（如 "FFFF0000" ）。
        

##### 主要命令：每个函数对应一个 CLI 子命令。

*   cmd\_info (207-232 行)：info 命令。打开工作簿，遍历所有 Sheet，收集并返回名称、维度、最大行列数等元数据。
    
*   cmd\_info (207-232 行)：read 命令。读取指定 Sheet 或范围的数据。根据 --format 参数，将数据输出为 CSV 文本、Markdown 表格或 JSON 对象。
    
*   cmd\_cell (268-287 行)：cell 命令。读取特定单元格的详细信息，包括值、是否为公式、数据类型以及合并状态。
    
*   cmd\_create (290-313 行)：create 命令。创建一个新的 Excel 文件。如果提供了 --sheets 参数，会重命名默认 Sheet 并创建额外的 Sheet。
    
*   cmd\_write (316-366 行)：write 命令。将 JSON 数据写入 Excel。支持三种 JSON 结构：
    
    *   二维列表 \[\[...\], \[...\]\]
        
    *   带 headers 和 rows 的字典
        
    *   普通的键值对字典（写入为两列）
        
*   cmd\_from\_csv (369-392 行)：from-csv 命令。读取 CSV 文件内容并写入新的 Excel 文件。
    
*   cmd\_from\_json (395-439 行)：from-json 命令。读取 JSON 文件内容并转换为 Excel。支持对象列表（自动提取键作为表头）或二维列表。
    
*   cmd\_edit (442-475 行)：edit 命令。修改单元格的值。包含智能类型转换（字符串转数字/布尔值），并支持通过 --formula 参数设置公式。
    
*   cmd\_add\_sheet (478-496 行)：add-sheet 命令。添加新工作表，可指定插入位置。
    
*   cmd\_rename\_sheet (499-518 行)：rename-sheet 命令。重命名现有的工作表。
    
*   cmd\_delete\_sheet (521-539 行)：delete-sheet 命令。删除指定的工作表。包含防止删除最后一个 Sheet 的保护逻辑。
    
*   cmd\_copy\_sheet (542-563 行)：copy-sheet 命令。复制一个工作表并赋予新名称。
    
*   cmd\_insert\_rows (566-581 行)：insert-rows 命令。在指定行号插入空行。
    
*   cmd\_insert\_cols (584-604 行)：nsert-cols 命令。在指定列号（支持字母或数字）插入空列。
    
*   cmd\_delete\_rows (607-622 行)：delete-rows 命令。删除指定行。
    
*   cmd\_delete\_cols (625-644 行)：delete-cols 命令。删除指定列。
    
*   cmd\_merge /cmd\_unmerge(647-676 行)：merge/unmerge 命令。合并/取消合并指定范围的单元格。
    
*   cmd\_format (679-734 行):遍历指定范围内的每个单元格，根据参数设置字体（Font）、填充（PatternFill）、对齐（Alignment）和边框（Border）。
    
*   cmd\_resize (737-762 行)：resize 命令。调整行高或列宽。支持多个参数（如 --row 1:30 ）。
    
*   cmd\_freeze (765-778 行)：freeze 命令。冻结窗格，使特定行列在滚动时保持可见。
    
*   cmd\_find (781-805 行)：find 命令。搜索包含特定文本的单元格。返回匹配单元格的坐标和值。
    
*   cmd\_replace (808-829 行)：replace 命令。在整个 Sheet 中查找并替换文本。
    
*   cmd\_to\_csv (832-850 行)：to-csv 命令。将指定 Sheet 导出为 CSV 文件。
    
*   cmd\_to\_json (853-882 行)：to-json 命令。将指定 Sheet 导出为 JSON 文件。假设第一行为表头。
    
*   cmd\_to\_markdown (885-894 行)：to-markdown 命令。将指定 Sheet 导出为 Markdown 表格并打印到控制台。
    

### 技能文件：

附件：《excel.zip》（见原钉钉文档，未包含在本仓库）