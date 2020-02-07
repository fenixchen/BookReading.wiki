# 一.  教科书介绍

# 二. 成绩安排



1. 人脸识别
2. 年纪预测
3. 性别预测
4. 五子棋

# 三. 概念学习

What is machine learning?

E + T = P

1. Supervised Learning - Labeled Data

   - classification分类, (离散的值), 分析男女, 人脸识别

   - regression回归, (连续的值), 分析年龄, 预测股票
   - 没有明确界限

2. Unsupervised Learning

3. Semi-Supervised Learning -  有的有标签, 有的没标签

4. Reinforcement learn - 遵守一定规则的情况下取最优解, 只关心结果

# 四, 内容概述

基于SVM的红细胞/白细胞分类

步骤:

- 输入图像
- 图像分割
  - 去除噪声和散焦
- 特征提取 - 选取特征
  - 面积 , 周长, 圆形度
- 分类
- 输出分类结果

# 五. 没有免费午餐定理

就是划线

预测函数, 在一些训练样本上表现好, 其他表现不好

直觉: 我们认为, 特征差距小的样本更可能是同一类

太阳每天升起, 也是一种预测

农夫养鸡, 打铃就喂鸡, 多次后鸡就预测打铃就有米, 这是一种预测, 几年后, 打铃把鸡杀掉了

与特征空间有关

# 六. 支持向量机-线性模型概念

Support Vector Machine

- 小样本方法

- 什么叫线性模型: 画一条直线把平面上的O和X分开

- 不能画出来叫非线性可分样本集

- 只要有一条, 就有无数条, 问题是哪条是最好的
- 找到一条线然后平行移动, 找到距离最大的, 找到中间的线

# 七. 支持向量机-线性模型数学描述

- SVM是最大化间隔的方法

- 左移右移擦到的向量为支持向量

## 定义

- 训练数据和标签($X_1, y_1, X_2, y_2, \ldots, X_n, y_n$)
- 线性模型找到平面$W_t * X + b = 0$,
- 线性可分的定义, 存在$W, b$, 使得任意i, 
  - 若$y_i = +1 $, 则$W^T + b >= 0$
  - 若$y_i = -1 $, 则$W^T + b < 0$
  - 变换一下:  $y_i * (W^T + b) >= 0$

## 优化问题

- 最小化 $||W||$
- 约束:  $y_i[W^TX_i + b] >= 1, i \in (1 \sim N)$ 
- 事实
  - 若$W^TX + b = 0$与$aW^TX + ab = 0$, 是同一个平面, $a \in R$
  
  - 若($\omega$, b) 满足前一个, 则满足后一个
  
  - 点到平面公式,  
    - 点$(x_0, y_0)$
    - 平面$w_1x + w2y + b = 0$
    - 距离$d = \frac{|W_1X_0 + W_2y_0 + b| }{\sqrt{W_1 ^ 2 + W_2 ^ 2}}$
    
  - 多维空间距离
    
    - 向量$X_0$
    - 超平面$W^TX + b = 0$
    - 距离 d= $\frac{|W^TX_0 + b|}{W}$
    
  - 用a去缩放, 使得$X_0$, (w,b) -> (aW, ab)
  
    $|W^TX_0 + b| = 1$, 
  
    此时d = $\frac{1}{||W||}$
  
    最小化$||W||$就是最大化d
  
    再看限制条件, 要求除了支持向量, 其他向量$|d| > 1$, 保证支持向量
  
    最小化$||W|$, => 最小化$\frac{1}{2}||W||^2$
  
    这是一个凸优化问题
  
  - 二次规划(Quadratic Programming)
  
    - 目标函数是二次项
  
    - 限制函数是一次项
  
    - 结果
  
      - 要么无解
      - 要么有一个极小值
  
    - 凸优化是可以解决的问题
  
      - 试探的方法
      - 随便找一个点
      - 顺着梯度下降
      - 非凸优化问题是不容易找的
  
      

# 八.  支持向量机-线性模型图形展示

使用libsvm, 线性可以分的情况下, 可以找到一条线分开O和X

# 九.支持向量机 - 非线性模型_改写目标函数和优化目标

处理非线性

- 最小化: $\frac{1}{2}||W||^2 + C\sum_{i=1}^n{\epsilon_i}$ (1)
- 限制条件
  - $y_i[W^TX_i + b] >= 1 - \epsilon_i$ (2)
  - $\epsilon_i >= 0$
- $\epsilon_i$足够大, 保证(2)必然成立, 但是不能太大, 最小化(1)
- $C\sum_{i=1}^n{\epsilon_i}$叫正则项
  - 没有解得情况加上解
  - 有解的情况避免 凹凸不平
- $C$是一个事先设定的参数
  - 取值不知道
  - 给一个范围, 比如-15到15, 每隔0.5取一个值
  - 比较好的方法, 因为需要试验的值比较少

# 十.支持向量机-非线性模型-低维到高维映射

- 只是限定直线是不能找到解得, 需要找到一条曲线
- 其他非SVM方法找其他的线
- SVN仍然找直线, 去高维的空间找直线
- 高维映射
  - $X -> \phi -> \phi(x)$
  - $\phi(x)$是高维的点
- 举例, 异或问题
  - X1 = [0,0] -> C1
  - X2 = [1,1] -> C1
  - X3 = [1,0] -> C2
  - X4 = [0,1] -> C2
  - $\phi(x): x=[a,b] -> \phi -> \phi(x) = [a^2, b^2,  a, b, ab]$
  - 两维到五维, 优化问题改成五维, 被线性超平面分开
  - w = [-1,-1,-1,-1,6]
  - b = 1
- $\phi(x)是无限维$
- 限制条件改为$y_i[W^T\phi(X_i) + b] >= 1 - \epsilon_i$ 
- 可以不知道$\phi(x)$的显式表达式
- 只需要知道核函数(kernel function): $K(X_1, X_2) = \phi(X_1)^T\phi(X_2)$
- 则优化式任然可解
- 核函数等于两个向量的内积

## 核函数

可以拆成$\phi(X_1)^T\phi(X_2)$

- 高斯核
- 多项式核

已知核函数, 如果优化

- 交换性: K(x1, x2) = k(x2, x1)
- 半正定性: 任意Ci, Xi, (i = 1-N), 有$\sum_{i=1}^N\sum_{j=1}^NC_iC_jK(X_i, X_j) >= 0$
- Mercer's Thermo

# 十一.支持向量机-非线性模型-原问题和对偶问题

- 只知道K, 不知道$\phi$, 解决优化问题
- 优化理论书籍
  - <<Convex Optimization>>
  - <<凸优化问题>>
  - <<NonLinear Programming>>

==TODO==

# 十二.支持向量机-非线性模型-原问题转换为对偶问题

==TODO== 

# 十三.支持向量机_核函数

==TODO==

# 十四.支持向量机_兵王问题规则

==TODO==

# 十五.支持向量机_兵王问题参数设置

==TODO==

# 十六.支持向量机_兵王问题测试结果

混淆矩阵

TP: 正样本识别为正样本

FN: 正样本识别为负样本

FP: 负样本识别为正样本

TN: 负样本识别为负样本

# 十七. ROC曲线

- TP + FN = 1

- FP + TN = 1

-  同一个系统TP增加, FP也增加

- 如果正样本容易识别为正样本, 那么也会把更多的负样本识别为正样本

- 好的东西进来, 也会让更多坏的东西进来

- ROC曲线, 横坐标FP, 纵坐标TP
- 人脸开门的场景
  - 数据库中存在, 就是 Positive
  - 看的是FP接近于0的时候, TP的高度
- 面积作为标准
- EER, 从1到1拉线, 是FP和FN相等时候的错误率, 表示系统性能

![image-20200206103202425](ZJU_ML.assets/image-20200206103202425.png)

# 十八.支持向量机_处理多类问题

==TODO==

# 十九.人工神经网络_神经元的数学模型

$x_1 * \omega_{k1} + x_2 * \omega_{k2} + \cdots + x_m * \omega_{km} + b_k \rightarrow \phi(*) \rightarrow y_k$

$y_k = \phi \lgroup \sum_{i=1}^m{\omega_{ki} + b_k}\rgroup = \phi(W_k^T + b)$

$\phi$ 激活函数

$b$ 偏置

$W_k$权重

## 感知器

从一些输入输出对(X, y)通过学习获得$W$和$b$

问题: 给定一些输入对$(X_i, y)$, 其中$y=\pm1$, 求一个函数$f(x), 使得f(x) = y$

感知器算法: 设置$f(x) = sign(W^TX + b)$, 从一堆输入输出中学习到W和b

# 二十.人工神经网络_感知器算法

1. 随机选择W, b

2. 取一个训练样本(X, y)

   - 如果$W^T + b > 0, 且 y =-1$, 则 $W = W -x, b = b -1$

     ​	模型大了, 减少W和b

   - 如果$W^T + b < 0, 且 y = +1$, 则 $W = W + x, b = b + 1$

     ​	模型小了, 增加W和b

3. 再取一个(X, y), 回到2

4. 终止条件, 所有输入输出对, 都不满足2, 退出

   

   证明: 线性的在有限步数能找到正确W和b, 区分

# 二十一. 人工神经网络_人工智能第一次寒冬

线性不可分概念

<<Perception>>

很多问题是非线性可分的

例子: 识别 一个二值图是否全联通

## 二十二. 多层神经网络

Multiple Layer Neural Network

![image-20200206113416118](ZJU_ML.assets/image-20200206113416118.png)
$$
\begin{aligned}
&a_1 = W11 * x_1 + W12 * x_2 + b_1\\
&a_2 = W21 * x_1 + W_22 * x2 + b2\\
&z_1 = \phi(a_1)\\
&z_2 = \phi(a_2)\\
&y = z_1 * w_1 + z_2 * w_2 + b3
\end{aligned}
$$
如果没有$\phi$, 最终可以换算为线性 函数, 等价于单层网络$y = W_1X_1 + W_2X_2 + b$

## 非线性函数

- 阶跃函数
  $$
  f(x)=\left\{\begin{array}{ll}
  1& x > 0,\\
  0& x \leq 0.\\
  \end{array}\right.
  $$

- 定理: 当$\phi(x)$为阶跃函数时, 多层神经网络可以解决所有非线性问题

# 二十二.人工神经网络_三层神经网络可以模拟任意决策面

定理:三层神经网络可以模拟所有决策面

决策面: 

举例: 二维情况下, 三角形内部为C1, 其他为C2, 坐标为x1, x2
$$
\begin{aligned}
& \omega_{11}x_1 + \omega_{12}x_2 + b1 = 0 \\
& \omega_{21}x_1 + \omega_{22}x_2 + b2 = 0 \\
& \omega_{31}x_1 + \omega_{32}x_2 + b3 = 0 \\
\end{aligned}
$$

- 表示三角形
  - 第一层: x1, x2
  - 权重: $W^{(1)} = [[W_{11}, W_(12)], [W_(21), W_(22)], [W_{31}, W_{32}]]$
  - 偏置(b1, b2, b3)
  - 第二层$W^{(2)}$  = [1, 1, 0]
  - 第二层偏置b = 2.5
  - 必须第一层输出的z1, z2, z3都为1是才能输出1
- 四边形类似

- 圆: 用无数条直线模拟

- 其他不规则图像都用直线模拟

- 两个三角形
  - 两个三角形全联机
  - 第二层权重[1, 1], b=[0.5]

1. 第一层, 输入计算的权重, 偏置

2. 第二层: 非线性函数

3. 第三层, 第二层权重



# 二十四.人工神经网络_后向传播算法

问题: 如何通过数据算出神经网络的参数, 如何选择合理的神经网络(每层神经元的个数)

BP(Back Propogation) Algorithm - 后向传播算法

主要思想: 梯度下降法求局部机制

(Gradient Descent Method)

- 随便找一个点$\omega_0$
- 梯度的计算: $\frac{df(w)}{dw}|w0$
- 如果梯度 == 0, 退出
- 否则$\omega_{K+1} = \omega_{k} - \alpha \frac{df(w)}{dw}|w_{k}$

证明:泰勒展开
$$
\begin{aligned}
&f(w + \Delta w) = f(w) + f'(w)|_w \Delta \cdot w + o(\Delta w) \\
&f(w_{k+1}) = f(w_k) + f'(w)|w_k \cdot (- \alpha f'(w)|w_{k}) + o(\Delta w) \\
&= f(w_k) - \alpha f'(w)^2 + o(\delta w) \\
&所以: f(w_{k+1}) < f(w_k)
\end{aligned}
$$

## BP算法推导

定义$E = 1/2 * (y - Y) ^ 2$

- 随机取($W_{11}, W_{12}, W_{21}, W{22}, b_1, b_2, w_1, w_2, b$)

- 对所有w, 求$\dfrac{\partial E}{w}$, 对所有b, 求$\dfrac{\partial E}{b}$

-  $W^{(新)} = W^{(旧)} - \alpha \cdot \dfrac{\partial E}{\partial w}|w^旧 $

  $b^{(新)} = b^{(旧)} - \alpha \cdot \dfrac{\partial E}{\partial b}|b^旧 $

- 当所有偏导为0时, 退出

$$
\begin{array}{ll}
\dfrac{dE}{dy} = (y - Y) \\
\dfrac{\partial E}{\partial a} = \dfrac{dE}{dy} \cdot \frac{\partial y}{\partial z} \cdot \frac{\partial Z}{\partial a}
= (y - Y)\cdot w1 \cdot \phi'(a_1)\\
\dfrac{\partial E}{\partial w_{11}} = \dfrac{\partial E}{\partial a} \cdot \dfrac{\partial a}{\partial w_{11}} = = (y - Y)\cdot w1 \cdot \phi'(a_1) \cdot x1

\end{array}
$$

阶跃函数$\phi(x)$不能求导, 因此改为其他非线性函数

- sigmoid函数, 
  - $\phi(x) = \dfrac{1}{1 + e ^ {-x}}$
  - $\phi'(x) = \phi(x)(1 - \phi(x))$
- tanh函数
  - $\phi(x) = \dfrac{e^x - e ^ {-x}}{e^x + e ^ {-x}}$
  - $\phi'(x) = 1 - \phi^2(x)$

-  Relu函数(Rectified Linear Units)
  $$
  \phi(x)=\begin{cases} 
  		x, & x > 0\\ 
  		0, & x \leq 0 
  	\end{cases}\\
  \phi'(x)=\begin{cases} 
  		1, & x > 0\\ 
  		0, & x \leq 0 
  	\end{cases}
  $$
  
- Leak Relu函数

$$
\phi(x)=\begin{cases} 
		x, & x > 0\\ 
		\beta x, & x \leq 0 
	\end{cases}\\
\phi'(x)=\begin{cases} 
		1, & x > 0\\ 
		\beta, & x \leq 0 
	\end{cases}
$$

X为向量
$$
X \rightarrow W^{(1)}X + b^{1} = a^{(1)} \rightarrow \phi(a^{(1)})
\rightarrow Z^{(2)}
$$


X是N  x 1的向量,  W是M x N的矩阵, 结果a为M x 1的向量

## BP算法

### 定义

1. 网络共有l层
2. $Z^{(k)}, a^{(k)}, b^{(k)}$是k层的向量, 与k层的神经元个数一致, 一个向量
3. 用$Z_i^{(k)}, a_i^{(k)}, b^{(k)}$表示第i个分量, 一个数
4. 用$y_i$表示y的第i个分类

### 算法

1. 随机初始化(W, b)

2. 训练样本(X, Y), 带入网络, 求出所有(Z, a, y) -> 前向传播

3. 链式法则求偏导

   $E=1/2 \cdot ||y - Y||^2$

   求所有

   $\dfrac{\partial E}{\partial w}, \dfrac{\partial E}{\partial b}$

设关键节点
$$
\delta_i^{(m)} = \dfrac{\partial E}{\partial Z_i ^ {(m)}}
$$

1. $$
   \delta_i^{(l)} = \dfrac{\partial E}{\partial Z_i ^ {(l)}}
   =\dfrac{\partial E}{\partial y_i} \cdot \dfrac{\partial y_i}{\partial Z^{(l)}}
   =(y - Y) \cdot \phi'(Z_i^{(l)})
   $$

2. 递推公式(1 <= m <= (l - 1))
   $$
   \delta_i^{(m)} = 
   \dfrac{\partial E}{\partial a_i^{(m)}} 
   \cdot 
   \dfrac{\partial a_i^{(m)}}{\partial Z_i^{(m)}} 
   = \phi'(Z_i^{(m)}) \cdot \sum_{j=1}^{Sm+1}\delta_j^{(m+1)}\cdot W_{ji}
   $$
   求出最后一层的delta, 然后从m+1层的delta算出m层的delta

3. 计算最终的W偏导
   $$
   \dfrac{\partial E}{\partial W_{ij}^{(m)}}
   =
   \delta_j^{(m)} 
   \cdot 
   a_i^{(m-1)}
   \\
   \dfrac{\partial E}{\partial b_{ij}^{(m)}}
   =
   \delta_j^{(m)}
   $$

4. 更新参数

   $W^{(新)} = W^{(旧)} - \alpha \cdot \dfrac{\partial E}{\partial w}|w^旧 $

   $b^{(新)} = b^{(旧)} - \alpha \cdot \dfrac{\partial E}{\partial b}|b^旧 $

# 二十五.人工神经网络_参数设置

## 训练建议

1. 一般情况下, Cost会随着训练减小, 如果有增大, 可能是模型不够复杂, 或者已经训练好

   训练过多, 不一定在测试集上更好, 叫**过拟合**

   尽信书,不如无书

2. 分出验证集, 目标是在验证集上获取最大识别率, 要保存验证集上识别率最大的参数

3. 调整学习率,学习率太大,不会很好的收敛, 学习率太少, 收敛太慢

- 训练集(Training Set)
- 测试集(Testing Set)
- 验证集(Validation Set)

要打乱所有数据集