设三角形的三个顶点分别为 $A(x_1,y_1,z_1)$，$B(x_2,y_2,z_2)$，$C(x_3,y_3,z_3)$，它们的重心为 $G(\frac{x_1+x_2+x_3}{3},\frac{y_1+y_2+y_3}{3},\frac{z_1+z_2+z_3}{3})$。

首先，由于 $x_1,x_2,x_3>0$，所以 $\frac{x_1+x_2+x_3}{3}>0$，同理 $\frac{y_1+y_2+y_3}{3}>0$，$\frac{z_1+z_2+z_3}{3}>0$，因此质心 $G$ 的三个坐标都大于零。

接下来，我们需要证明点 $G$ 在三角形 $ABC$ 内部。假设点 $G$ 不在三角形 $ABC$ 内部，那么它一定在三角形的某个边界上或者在三角形的外部。

如果点 $G$ 在三角形的某个边界上，那么它一定是三角形的某个顶点，此时 $G$ 的坐标显然不满足三个坐标大于零的条件，与题意矛盾，因此假设不成立。

如果点 $G$ 在三角形的外部，那么我们可以作一条从点 $G$ 到三角形内部的射线，这条射线与三角形的某条边界相交于点 $P$，如下图所示：

三角形

我们知道，对于任意一个点 $X$，它到三角形 $ABC$ 的距离可以表示为 $d(X,ABC)=\frac{2S_{ABC}}{AB \times AC \times BC}$，其中 $S_{ABC}$ 表示三角形 $ABC$ 的面积。因此，点 $G$ 到三角形 $ABC$ 的距离为：

$$
\begin{aligned}
d(G,ABC)&=\frac{2S_{ABC}}{AB \times AC \times BC}\
&=\frac{2}{AB \times AC \times BC}\cdot\frac{1}{2}\cdot|\overrightarrow{AB}\times\overrightarrow{AC}|\
&=\frac{1}{AB \times AC \times BC}\cdot|\overrightarrow{AB}\times\overrightarrow{AC}|
\end{aligned}
$$

又因为 $\overrightarrow{AP}$ 在 $\overrightarrow{AB}$ 和 $\overrightarrow{AC}$ 的张成的平面内，所以可以表示为 $\overrightarrow{AP}=u\overrightarrow{AB}+v\overrightarrow{AC}$，其中 $u,v$ 是实数。由于 $\overrightarrow{AP}$ 在 $\overrightarrow{AB}$ 和 $\overrightarrow{AC}$ 的张成的平面内，所以 $u+v=1$。

因此，$\overrightarrow{AB}\times\overrightarrow{AC}$ 和 $\overrightarrow{AP}\times\overrightarrow{AB}$ 的方向相反，$\overrightarrow{AP}\times\overrightarrow{AC}$ 和 $\overrightarrow{AP}\times\overrightarrow{AB}$ 的方向相同。因此，有：

$$
\begin{aligned}
|\overrightarrow{AB}\times\overrightarrow{AC}|-|\overrightarrow{AP}\times\overrightarrow{AB}|&=|\overrightarrow{AP}\times\overrightarrow{AC}|\
&=|u\overrightarrow{AB}\times\overrightarrow{AC}+v\overrightarrow{AC}\times\overrightarrow{AB}|\
&=|(u+v)\overrightarrow{AB}\times\overrightarrow{AC}|\
&=|\overrightarrow{AB}\times\overrightarrow{AC}|
\end{aligned}
$$

因此，$|\overrightarrow{AP}\times\overrightarrow{AB}|=\frac{1}{2}|\overrightarrow{AB}\times\overrightarrow{AC}|$。

同理可得 $|\overrightarrow{AP}\times\overrightarrow{AC}|=\frac{1}{2}|\overrightarrow{AB}\times\overrightarrow{AC}|$。

综上所述，我们有：

$$
\begin{aligned}
d(G,ABC)&=\frac{1}{AB \times AC \times BC}\cdot|\overrightarrow{AB}\times\overrightarrow{AC}|\
&=\frac{1}{2AB \times AC \times BC}\cdot|\overrightarrow{AP}\times\overrightarrow{AB}|+\frac{1}{2AB \times AC \times BC}\cdot|\overrightarrow{AP}\times\overrightarrow{AC}|\
&=\frac{1}{4S_{ABC}}\cdot|\overrightarrow{AP}\times\overrightarrow{AB}|+\frac{1}{4S_{ABC}}\cdot|\overrightarrow{AP}\times\overrightarrow{AC}|\
&=\frac{1}{4S_{ABC}}\cdot|\overrightarrow{AP}\times(\overrightarrow{AB}+\overrightarrow{AC})|\
&=\frac{1}{4S_{ABC}}\cdot|\overrightarrow{AP}\times\overrightarrow{BC}|
\end{aligned}
$$

注意到 $\overrightarrow{AP}\times\overrightarrow{BC}$ 的方向和 $\overrightarrow{AB}\times\overrightarrow{AC}$ 的方向相同，因此 $|\overrightarrow{AP}\times\overrightarrow{BC}|=2S_{ABC}$，代入上式得到：

$$
d(G,ABC)=\frac{1}{2}
$$

也就是说，点 $G$ 到三角形 $ABC$ 的距离为 $\frac{1}{2}$。但是我们知道，三角形内部任意一点到三角形的距离都小于 $\frac{1}{2}$，因此点 $G$ 不可能在三角形外部。综上所述，点 $G$ 在三角形 $ABC$ 内部，且满足三个坐标大于零的条件。