负责管理场景的渲染过程。

组成场景的对象包括Prop，照相机（vtkCamera）和光照（vtkLight）都被整合到一个vtkRenderer对象中。一个vtkRenderWindow中可以有多个vtkRenderer对象，而这些vtkRenderer可以渲染在窗口中不同的矩形区域中（即视口）或者覆盖整个窗口区域。

vtkRenderer：：AddActor（）：该方法用于将Prop类型的对象添加到渲染场景中。

vtkRenderer：：SetBackground（）：该方法是从vtkRenderer的父类vtkViewport继承的，用于设置渲染场景的背景颜色，用R、G、B的格式设置，三个分量的取值为0.0～1.0。（0.0，0.0，0.0）为黑色，（1.0，1.0，1.0）为白色。除了可以设置单一的背景颜色之外，还可以设置渐变的背景颜色，vtkViewport：：SetBackground2（）用于设置渐变的另外一种颜色，但是要使背景颜色渐变生效或者关闭，必须调用以下的方法。

vtkViewport：：SetGradientBackground（bool）：参数为0时，关闭，反之，打开。

vtkViewport：：GradientBackgroundOn（）该方法用于打开背景颜色渐变效果，相当于调用方法SetGradientBackground（1）。

vtkViewport：：GradientBackgroundOff（）：该方法用于关闭背景颜色渐变效果。相当于调用方法SetGradientBackground（0）。