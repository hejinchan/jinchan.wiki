array的大小必须是个常量表达式，也就是一个不需要在运行时求值的表达式。以下程序代码是个例子，其中声明了pell_seq是个array，内含18个整数元素。
```bash
const int seq_size = 18;
int pell_seq[ seq_size ];
```

定义vector object，我们首先必须包含vector头文件。vector是个class template，所以我们必须在类名之后的尖括号内指定其元素类型，其大小则写在小括号中，大小并不一定得是个常量表达式。下列程序代码将pell_seq定义为一个vector object，可存储18个int元素，每个元素的初始值为0。
```bash
#include<vector>
vector<int> pell_seq( seq_size );
```
初始化列表内的元素个数，不能超过array的大小。如果前者的元素数量小于array的大小，其余的元素值会被初始化为0.如果我们愿意，可以让编译器根据初值的数量，自行计算出array的大小：
```bash
int elem_seq[] = {1, 2, 3, 3, 4, 7, 2, 5, 12};
```

veator不支持上述这种初始化列表。有个冗长的写法可以为每个元素指定其值：
```bash
vector<int> elem_seq( seq_size );
elem_seq[ 0 ] = 1;
elem_seq[ 1 ] = 2;
...
```
另一个方法是利用一个已初始化的array作为该vector的初值：
```bash
int elem_vals[ seq_size ] = {1, 2, 3, 3, 4, 7, 2, 5, 12};

//以elem_vals的值来初始化elem_seq
vector<int> elem_seq( elem_vals, elem_vals+seq_size );
```
array和vector之间存在一点差异，那就是vector知道自己的大小是多少。for循环迭代array的做法，如果应用于vector之上，情况将稍有不同：
```bash
//elem_seq.size()会返回elem_seq这个vector
//所包含的元素个数
cout << "The first" << elem_seq.size()
     << "elements of the pell Series:\n\t";

for( int ix = 0; ix < elem_seq.size(); ++ix )
     cout << pell_seq[ ix ] << ' ';
```
