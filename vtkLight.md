灯光和相机是三维渲染场景必备的要素，如果没有指定，vtkRenderer会自动创建默认的灯光和相机。

VTK里用类vtkLight来表示渲染场景中的灯光。与现实中的灯光类似，VTK中的vtkLight实例也可以打开、关闭，设置灯光的颜色，照射位置（焦点），灯光所在的位置、强度等。

vtkLight可以分为位置灯光（Positional Light，也叫聚光灯）和方向灯光（Direction Light）。

位置灯光是光源位置在渲染场景中的某个位置，可以指定灯光的衰减值、锥角等;

方向灯光即光源位置在无穷远，可以认为光线是平行的，比如自然界中的太阳光。

光源的位置和焦点的连线定义光线的方向，默认的vtkLight为方向灯光。

vtkLight的常用方法如下：

SetColor（）：设置灯光的颜色，以RGB的形式指定颜色。

SetPosition（）：设置灯光位置。

SetFocalPoint（）：设置灯光焦点。

SetIntensity（）：设置灯光的强度。

SetSwitch（）/SwitchOn（）/SwitchOff（）：打开或关闭对应的灯光。

