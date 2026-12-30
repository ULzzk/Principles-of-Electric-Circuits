# 真值表、卡诺图与全 NAND 实现

[← 直流偏置与小信号模型](../06_BJT共射极放大器/01_直流偏置与小信号模型.md)　·　[总目录](../README.md)　·　[考题索引](../09_经典题目索引.md)　·　[公式](../08_考前核心公式汇总.md)

**考试定位**　数字逻辑 1 题 10 分｜H8 是完整模板。先按位列真值，再画图，最后逐行验证实现。

**原页顺序**　[数字1 p.1](../../../PPT/III%20Digital%20Circuits_1_%20Introduction%20%26%20Logical%20operation_updated.pdf#page=1) · [数字2 p.15](../../../PPT/III%20Digital%20Circuits_2_%20Logic%20Circuit%20Simplification%20Using%20Karnaugh%20Maps_updated.pdf#page=15) · [数字2 p.24](../../../PPT/III%20Digital%20Circuits_2_%20Logic%20Circuit%20Simplification%20Using%20Karnaugh%20Maps_updated.pdf#page=24) · [复习 p.57](../../../PPT/Final%20Review.pdf#page=57) · [复习 p.59](../../../PPT/Final%20Review.pdf#page=59)

> **25:00–26:16**　老师从表达式讲到两种门实现，重复提到“全用与非门”，并指出“这个一是可以多次用的，而且这里是可以回头的，可以卷绕的”。答题别停在最简式。

## 从门图读回函数

逻辑加号是 OR，并置是 AND，横线表示 NOT。先处理括号和反相，再 AND，最后 OR。每个小圆圈表示局部反相。先给中间导线命名，再逐层写出输出，避免丢掉作用于整组的横线。

| A | B | AND | OR | XOR | NAND | NOR | XNOR |
|---|---|---|---|---|---|---|---|
|0|0|0|0|0|1|1|1|
|0|1|0|1|1|1|0|0|
|1|0|0|1|1|1|0|0|
|1|1|1|1|0|0|0|1|

$A\oplus B=\bar AB+A\bar B$。吸收律 $A+AB=A(1+B)=A$。合并律 $XA+X\bar A=X$ 正是卡诺图消去一个变量的原因。德摩根 $\overline{AB}=\bar A+\bar B$，$\overline{A+B}=\bar A\bar B$。例，$U=\overline{AB}$、$V=\overline{A\bar B}$，最后 NAND 得 $\overline{UV}=AB+A\bar B=A$。代 $A=0,1$ 分别得常 0、常 1，完成反查。

## 画图与最小化的次序

以 ABCD 为高位到低位，最小项编号 $m=8A+4B+2C+D$。将真值表的 1 放到行列都是 00、01、11、10 的格子。相邻必须恰好一位不同，上下和左右边界相接，四角能合围，对角不相邻。

**SOP** 圈 1，矩形大小为 $1,2,4,8,16$。先找只有一种覆盖方式的 1，再补最少的组，尽量消去更多变量。X 可用可不用，0 禁入。组内固定 1 写原变量，固定 0 写反变量，变化的删去。**POS** 圈 0，组内固定 0 写原变量，固定 1 写反变量，组内相加、组间相乘。不要为了每格只用一次留下多余变量。

<a id="ex-G-1"></a>

## G-1　四变量完整设计与两种门图

**A 级**　H8 Q1 · [作业 p.1](../../../%E4%BD%9C%E4%B8%9A/H8.pdf#page=1)

![H8 Q1 原图](../assets/H81.png)

原式五项依次为 $\bar AB\bar C\bar D,\ \bar ABC\bar D,\ AB\bar CD,\ ABCD,\ A\bar BCD$，即 $\Sigma m(4,6,11,13,15)$。题目依次要求真值表、卡诺图、基本门、全 NAND。左右两半各八行，A 为最高位。

| m | A B C D | F | m | A B C D | F |
|---:|---|---:|---:|---|---:|
|0|0 0 0 0|0|8|1 0 0 0|0|
|1|0 0 0 1|0|9|1 0 0 1|0|
|2|0 0 1 0|0|10|1 0 1 0|0|
|3|0 0 1 1|0|11|1 0 1 1|1|
|4|0 1 0 0|1|12|1 1 0 0|0|
|5|0 1 0 1|0|13|1 1 0 1|1|
|6|0 1 1 0|1|14|1 1 1 0|0|
|7|0 1 1 1|0|15|1 1 1 1|1|


![左为 H8，右为复习页 57 右上图的修正。两图均以 AB 为列，CD 为行](../assets/kmap.png)

*左为 H8，右为复习页 57 右上图的修正。两图均以 AB 为列，CD 为行*


$(4,6)$ 跨上、下边界消 C，留下 $\bar AB\bar D$。$(13,15)$ 消 C 留 $ABD$。$(11,15)$ 消 B 留 $ACD$。11 和 13 不相邻，各自都靠 15 配对。没有合法四格，三组都必需。

$$
\boxed{F=\bar AB\bar D+ABD+ACD}.
$$

**基本门**　反相 A、D 后，用三个三输入 AND 产生乘积，再用 OR。**全 NAND**　令 $N(x,y)=\overline{xy}$，同一输入并接得 $N(A,A)=\bar A$、$N(D,D)=\bar D$。双重取反后

$$
F=\overline{\overline{\bar AB\bar D}\cdot\overline{ABD}\cdot\overline{ACD}}.
$$


![左为 AND–OR，右为 NAND–NAND。相同网络名代表同一根线，反相器给出共用信号](../assets/gates.png)

*左为 AND–OR，右为 NAND–NAND。相同网络名代表同一根线，反相器给出共用信号*


**变式**　若只准二输入 NAND，三输入 NAND 可用 $t=N(a,b)$，$u=N(t,t)$，再 $N(u,c)$。直接 $N(N(a,b),c)$ 会在中途多一次反相。检查 1111 时后两项同时为真，OR 仍得 1；误用 XOR 会算成 0。

<a id="ex-G-2"></a>

## G-2　卷绕和重复使用

**A 级**　Final Review p.57 纠错 · [课件 p.57](../../../PPT/Final%20Review.pdf#page=57)

![Final Review p.57 纠错 原图](../assets/P14x57.png)

**先分清左右两题。** 右上图印有 “Be careful — this is incorrect.”。橙黄圈位于列 AB=11、行 CD=00，即 12。正下方 13 为 0，不能向下直接并。最下方同列 14 为 1，可以跨边界与 12 圈成一对。14 仍参与右下四格。具体指示动作无录像，以下按右图逐格化简。

右图 $\Sigma m(1,5,10,11,12,14,15)$。粉色 $(1,5)$ 得 $\bar A\bar C D$，绿色 $(10,11,14,15)$ 得 $AC$，卷绕 $(12,14)$ 得 $AB\bar D$。故 $Y=\bar A\bar C D+AC+AB\bar D$。若 12 单列，得到 $AB\bar C\bar D$，真值仍相同，但多一个文字。

**左图独立练习**　表中 $\Sigma m(1,2,3,5,11,15)$，9 为 X。可圈 $(1,5),(2,3),(11,15)$，得 $\bar A\bar C D+\bar A\bar B C+ACD$。逐项展开覆盖全部六个 1 且无 0，X 未使用。不要从左图抄 X 到右图。

<a id="ex-G-3"></a>

## G-3　三变量复用与反向验证

**B 级**　数字 2 · Practice p.32 · [课件 p.32](../../../PPT/III%20Digital%20Circuits_2_%20Logic%20Circuit%20Simplification%20Using%20Karnaugh%20Maps_updated.pdf#page=32)

![数字 2 · Practice p.32 原图](../assets/P27x32.png)

$F(P,Q,R)=\Sigma m(0,1,3,5,7)$。四个奇数覆盖所有 $R=1$，剩下 0 与 1 配对，固定 $P=Q=0$。得 $F=R+\bar P\bar Q$。也可由 $R+\bar P\bar Q\bar R$ 用吸收化简。全 NAND 得 $N(N(R,R),N(N(P,P),N(Q,Q)))$。若只剩奇数四格，直接输出 R。

<a id="ex-G-4"></a>

## G-4　从功能设计一位全加器

**C 级**　Final Review p.58 · [课件 p.58](../../../PPT/Final%20Review.pdf#page=58)

![Final Review p.58 原图](../assets/P14x58.png)

作为未标“不考”的组合设计例。输入 $A,B,C_{in}$ 共有 0、1、2、3 个 1 时，二进制结果分别为 00、01、10、11。低位在奇数个 1 时为 1，故 $S=A\oplus B\oplus C_{in}$。高位至少有两个 1，故 $C_o=AB+AC_{in}+BC_{in}$。三对重叠圈都经过 111。用三个两输入 NAND 后接三输入 NAND 即得进位。若只要半加器，令 $C_{in}=0$ 得 $S=A\oplus B,C_o=AB$。不能以三输入 OR 代进位，001 就会错。
## 闭卷变式

**不看图自测**　化简 $F(A,B,C,D)=\Sigma m(0,2,8,10)$，仅用二输入 NAND。

**核对**　四角卷绕，B、D 均为 0，故 $F=\bar B\bar D$。先 $u=N(B,B)$、$v=N(D,D)$，再 $w=N(u,v)$、$F=N(w,w)$。最后一级把低有效结果反相回来。

## 收卷前自查

| 核心关系 | 推荐再练 |
|---|---|
| $XA+X\bar A=X$；$\bar A=N(A,A)$；SOP 双重取反得到 NAND–NAND | H8 三页，数字 2 pp.29–37，复习 pp.53–59 |

- [ ] 是否按 Gray 顺序而非二进制顺序画图？
- [ ] 是否覆盖全部 1 且没有误圈 0？
- [ ] 是否连反相器都使用 NAND？

[← 直流偏置与小信号模型](../06_BJT共射极放大器/01_直流偏置与小信号模型.md)　·　[总目录](../README.md)　·　[考题索引](../09_经典题目索引.md)　·　[公式](../08_考前核心公式汇总.md)
