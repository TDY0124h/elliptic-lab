# elliptic-lab

An interactive project for learning about elliptic curves, built with AI-assisted coding.

## 椭圆曲线实验室

用浏览器打开 [首页](index.html) 即可离线运行。两个页面共用顶部导航，无需安装依赖。

- 在判别式页面固定 a = −3，拖动 b 从 1 到 3，观察两支在 b = 2 时相交。
- 在[模 11 点加法](groups/index.html)页面切换自相交曲线、尖点曲线和光滑椭圆曲线，选择 P、Q，比较弦切法与参数运算的结果。

奇异曲线的群只包含光滑点，并计入无穷远点。分裂结点例子用 u = (y − x)/(y + x) 对应非零元素乘法，尖点例子用 u = x/y 对应加法。
