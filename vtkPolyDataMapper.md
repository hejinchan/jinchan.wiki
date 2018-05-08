该类用于渲染多边形几何数据（vtkPolyData），派生自类vtkMapper，将输入的数据转换为几何图元（点、线、多边形）进行渲染。

vtkPolyDataMapper：：SetInputConnection（）是VTK可视化管线的输入数据接口，对应的可视化管线的输出数据接口为GetOutputPort（）;VTK5.0之前的版本使用SetInput（）和GetOutput（）作为输入输出接口，VTK5.X版本保留了对这两个接口的支持。