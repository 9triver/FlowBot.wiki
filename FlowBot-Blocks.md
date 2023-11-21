FlowBot Blocks是面向FlowBot所支持的应用场景（例如Excel自动操作）在Blockly中的自定义[Block](https://developers.google.com/blockly/guides/create-custom-blocks/overview)。本项目中包括：

Basic Excel operation:
* Open Excel（打开Excel文档）-> openExcel %1(文件名)
* Save Excel（保存Excel文档）-> And SaveExcel (需先打开文档) 

Row and Col operation:
* Fetech Row（获取一行（所有列））
* Fetech Column（获取一列（所有行））
* Fetech Cell（获取单元格）
* dismantle Column (拆分不同列)
* Sum and merge Col (求和并合并不同列)

List operation:
* Remove Null(去除表格空值)
* dismantle list(拆分成小表)
* compare with other(与其他数据进行比对)
* merge list(合并表项)
