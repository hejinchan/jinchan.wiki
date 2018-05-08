该类派生自vtkPolyDataAlgorithm。

顾名思义，vtkCylinderSource生成的数据类型就是vtkPolyData。

它主要是生成一个中心在渲染场景原点的柱体，柱体的长轴沿着Y轴，柱体的高度、截面半径等都可以任意指定。

vtkCylinderSource：：SetHeight（） 设置柱体的高

vtkCylinderSource：：SetRadius（） 设置柱体横截面的半径

vtkCylinderSource：：SetResolution（） 设置柱体横截面的等边多边形的边数