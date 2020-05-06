# Chart

[TOC]

## Chart Studio

https://chart-studio.plotly.com/create/#/

![4](pic/chart/4.gif)



## flow CSV Viewer

https://www.microsoft.com/zh-tw/p/flow-csv-viewer/9nq7z06vrxbw?activetab=pivot:overviewtab

![008](pic/chart/008.gif)

## C# Chart

```c#
// --------------------------------------------
// chart style
// --------------------------------------------
var chart_area = this.chart_main.ChartAreas[0];
chart_area.ShadowOffset = 3; // 陰影
chart_area.AxisX.MajorGrid.Enabled = false; // x軸 網格線條不顯示
chart_area.AxisX.LabelStyle.Enabled = false; // x軸 文字不顯示
chart_area.AxisX.MajorTickMark.LineWidth = 3; // x軸刻度

chart_area.AxisY.MajorGrid.LineDashStyle = ChartDashStyle.Dash; // y軸 網格線條            
chart_area.AxisY.MajorGrid.LineColor = Color.WhiteSmoke;
chart_area.AxisY.MajorGrid.LineWidth = 3;

//chart_area.AxisY.IsLabelAutoFit = false;
chart_area.AxisY.LabelAutoFitStyle = LabelAutoFitStyles.DecreaseFont; 
```



# [Home](./Home)