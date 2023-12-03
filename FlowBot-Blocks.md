FlowBot Blocks是面向FlowBot所支持的应用场景（例如Excel自动操作）在Blockly中的自定义[Block](https://developers.google.com/blockly/guides/create-custom-blocks/overview)。本项目中包括：

**Workbook operation**

* Open Workbook {path} As {var} : 打开Excel文档
    * path: Excel 文档路径，为空表示新建文档
    
    * var: 表示文档的变量名
    
    * ```
        {var} = ExcelApplication()
        {var}.open_application(visible=True)
        {var}.open_workbook('{path}')
        ```
* {workbook} Save Workbook {path} : 保存 Excel 文档
    
    * workbook: Excel 文档变量名
    
    * path: 目标保存路径，为空表示在文档原位置覆盖保存
    
    * ```
        # path is empty
        {workbook}.save_excel()
        # path is not empty
        {workbook}.save_excel_as(filename={path})
        ```
    

**Sheet operation**

* {workbook} Create Sheet {name} : 新建表

    * workbook: Excel 文档变量名

    * name: 新建的表名

* {workbook} Set Active Sheet {name} : 改变活跃中的表

    * workbook: Excel 文档变量名

    * name: 将要设为活跃的表名

* merge sheet (合并表)

**Row and Column and Cell operation**

* {workbook} Move Active Cell {row_change} {column_change} : 移动活跃单元格

    * workbook: Excel 文档变量名

    * row_change: 行变化，默认为0

    * column_change: 列变化，默认为0

    * ```
        {workbook}.move_active_cell(row_change={row_change}, column_change={column_change})
        ```

* {workbook} Set Active Cell {row} {column} : 设置活跃单元格

    * workbook: Excel 文档变量名

    * row: 行号

    * column: 列号

    * ```
        {workbook}.set_active_cell(row={row}, column={column})
        ```

* {workbook} Fetch Cell  {row} {column} As {var} : 获取单元格

    * workbook: Excel 文档变量名

    * row: 行号，为空则采用当前获取行

    * column: 列号，为空则采用当前活跃列

    * var: 表示获取结果的变量名

    * ```
        {var} = {workbook}.read_from_cells(row={row}, column={column})
        ```

* {workbook} Fetch Row {row} {column_from} {column_to} As {var} :  获取一行

    * workbook: Excel 文档变量名

    * row: 行号，为空则采用当前活跃行

    * column_from: 起点列号，为空则采用第一列

    * column_to: 终点列号，为空则读取到空值为止

    * var: 表示获取结果的变量名

    * ```
        {var} = {workbook}.read_row(row={row}, column_from={column_from}, column_to={column_to})
        ```

* {workbook} Fetch Column {column} {row_from} {row_to} As {var} :  获取一列
    * workbook: Excel 文档变量名

    * column: 列号，为空则采用当前活跃列

    * row_from: 起点行号，为空则采用第一行

    * row_to: 终点行号，为空则读取到空值为止

    * var: 表示获取结果的变量名

    * ```
        {var} = {workbook}.read_column(column={column}, row_from={row_from}, row_to={row_to})
        ```

* {workbook} Fetch area {row_from} {row_to} {column_from} {column_to} {header} As {var} : 获取一个区域

    * workbook: Excel 文档变量名

    * row_from: 起点行号

    * row_to: 终点行号

    * column_from: 起点列号

    * column_to: 终点列号

    * header: 是否将第一行作为列名

    * var: 表示获取结果的变量名

    * ```
        {var} = {workbook}.read_area(row_from={row_from}, row_to={row_to}, column_from={column_from}, column_to={column_to}, header={header})
        ```

* Insert Column (插入列)

* Insert Row (插入行)

* {workbook} Set Cell {row} {column} {value} : 设置单元格的值

    * workbook: Excel 文档变量名

    * row: 行号，为空则采用当前获取行
    * column: 列号，为空则采用当前活跃列
    * value: 待写入的值

    * ```
        {workbook}.write_to_cells(row={row}, column={column}, value={value})
        ```

        

**Statistic operation**

* 数据比较
* 数据计算