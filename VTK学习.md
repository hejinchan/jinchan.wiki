（1）VTK编译：

https://www.vtk.org/Wiki/VTK/Configure_and_Build#Download_And_Install_CMake

ccmake -DCMAKE_BUILD_TYPE:STRING=Release DQt5_DIR:PATH=/usr/package/qt-everywhere-build-5.10.0/lib/cmake/Qt5 ../VTK

（2）设置环境变量： 例如vtkConfigure.cmake在home/hejinchan/VTK-USE/VTK-build中，用export命令设置如下：

export PATH=$PATH:/home/hejinchan/VTK-USE/VTK-build

（3）VTK学习资料：

https://lorensen.github.io/VTKExamples/site/Cxx/#hello-world

* [[学习资料与信息整合]]