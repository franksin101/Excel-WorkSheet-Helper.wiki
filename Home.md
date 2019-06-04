這是一個 Excel VBA 幫助操作的 Class 
您可以下載 WSHelper.cls，然後，匯入 VBA 專案 就可以在你的專案中自由宣告該 Class ，並加速 Excel 的 操作


其語法如下 :
`' 這是一個 WSHelper 的 Class`
`Dim ws As New WSHelper`
`ws.setSheetName = "..." ' 指定的 工作表名稱`

`' ...`

`Set ws = Nothing ' 結束後，釋放不用的物件`
