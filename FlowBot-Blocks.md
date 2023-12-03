FlowBot Blocks是面向FlowBot所支持的应用场景（例如Excel自动操作）在Blockly中的自定义[Block](https://developers.google.com/blockly/guides/create-custom-blocks/overview)。本项目中包括：

Workbook operation:
* Open Workbook (打开Excel文档)-> openExcel %1 (文件名)
    * 新建和打开已有？
* Save Workbook (保存Excel文档)-> And SaveExcel (需先打开文FlowBot Blocks是面向FlowBot所支持的应用场景（例如Excel自动操作）在Blockly中的自定义[Block](https://developers.google.com/blockly/guides/create-custom-blocks/overview)。本项目中包括：

Workbook operation:
* Open Workbook {path} As {var} : 打开Excel文档
    * path: Excel 文档路径，为空表示新建文档
    * var: 表示文档的变量名
* Save Workbook {path} : 保存 Excel 文档
    * path: 目标保存路径，为空表示在文档原位置覆盖保存

Sheet operation:
* Create Sheet {name} : 新建表
    * name: 新建的表名

* Set Active Sheet {name} : 改变活跃中的表
    * name: 将要设为活跃的表名

* merge sheet (合并表)

Row and Column and Cell operation:
* Move Active Cell {row_change} {column_change} : 移动活跃单元格
    * row_change: 行变化
    * column_change: 列变化

* Set Active Cell {row} {column} : 设置活跃单元格
    * row: 行号
    * column: 列号
* Fetch Cell  {row} {column} As {var} : 获取单元格
    * row: 行号，为空则采用当前获取行
    * column: 列号，为空则采用当前活跃列
    * var: 表示获取结果的变量名
* Fetch Row {row} {column_from} {column_to} As {var}:  获取一行
    * row: 行号，为空则采用当前活跃行
    * column_from: 起点列号，为空则采用第一列
    * column_to: 终点列号，为空则读取到空值为止
    * var: 表示获取结果的变量名

* Fetch Column {column} {row_from} {row_to} As {var}:  获取一列
    * column: 列号，为空则采用当前活跃列
    * row_from: 起点行号，为空则采用第一行
    * row_to: 终点行号，为空则读取到空值为止
    * var: 表示获取结果的变量名
* Fetch area {row_from} {row_to} {column_from} {column_to} {header} As {var} : 获取一个区域
    * row_from: 起点行号
    * row_to: 终点行号
    * column_from: 起点列号
    * column_to: 终点列号
    * header: 是否将第一行作为列名
    * var: 表示获取结果的变量名
* Insert Column (插入列)
* Insert Row (插入行)
* Set Cell (设置单元格的值)

Statistic operation:
* 数据比较
* 数据计算档) 
    * 覆盖保存和另存为？

Sheet operation:
* Create Sheet
* Set Active Sheet
* merge sheet (合并表)

Row and Column and Cell operation:
* Move Active Cell (移动活跃单元格)
* Set Active Cell (设置活跃单元格)
* Fetch Cell (获取单元格)
* Fetch Row (获取一行(所有列))
    * 部分列和所有列？
* Fetch Column (获取一列(所有行))
    * 部分行和所有行？
* Fetch area
    * 部分区域和全部区域？
    * 以第一行为字段名？
* Insert Column (插入列)
* Insert Row (插入行)
* Set Cell (设置单元格的值)

Statistic operation:
* 数据比较
* 数据计算