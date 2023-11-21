FlowBot Blocks是面向FlowBot所支持的应用场景（例如Excel自动操作）在Blockly中的自定义[Block](https://developers.google.com/blockly/guides/create-custom-blocks/overview)。本项目中包括：

Workbook operation:
* Open Workbook (打开Excel文档)-> openExcel %1 (文件名)
    * 新建和打开已有？
* Save Workbook (保存Excel文档)-> And SaveExcel (需先打开文档) 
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