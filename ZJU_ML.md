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

## 参数设置

1. 随机梯度下降(Stochastic Gradient  Ascent)

- 输入一批样本, 求出这一堆样本(mini-Batch)的平均梯度, 然后根据平均值改变参数

- 一般batch数量为50-200
  - 分batch
  - 循环迭代
    - 得到batch_x[batch_size], batch_y[batch_size]
    - nn_forward(batch_x, batch_y)
      - cost = 1/2 * (y - Y)^2
    - nn_backpropgation(batch_y)
      - w_grad[] = nn.a[]/m
      - b_grad[] = nn.theta/m
    - nn_apply_gradient(nn)

## 激活函数

- sigmoid
- tanh

## 训练数据初始化

### 均值和方差的归一化

$$
newX = \dfrac{X - mean(X)}{std(X)}
$$

### (W, b)的初始化

**梯度消失现象**: 如果$W^TX + b$一开始很大或者很小, 梯度将趋近于0, 反向传播的梯度也趋近于0, 导致训练缓慢

 一开始让$W^TX + b$刚开始取0附近

初始化的有效方法

d = (W, b)所在层的神经元个数

(W, b)初始化从区间$(-\dfrac{1}{\sqrt d}, \dfrac{1}{\sqrt d})$均匀随机取值

X服从(0, 1)的正态分布, (W, b)是均匀分布, 则$W^TX + b$是均值为0, 方差为1/3的正太分布

非线性函数在(-1/3, 1/3)这一段梯度较大

## Batch Normalization

希望每一层获得的值在0附近, 那么我们在每一层的值做基于均值和方差的归一化
$$
\begin{aligned}
&\mu_B    \leftarrow \frac{1}{m}\sum_{i=1}^mx_i \qquad //mini-batch\,mean\\
&\sigma_B^2 \leftarrow \frac{1}{m}\sum_{i=1}^m {(x_i - \mu_B)^2} \qquad 
// mini-batch\,variance\\
&\hat{x_i} \leftarrow \dfrac{x_i - \mu_B }{\sqrt{\sigma }} \qquad // normalize\\
&y_i \leftarrow \gamma \hat x_i + \beta \equiv BN_{\gamma,\beta}(X_i) //scale \, and \, shift
\end{aligned}
$$
针对每一次数据做均值和方差

缺点: 大多数数据在线性范围类, 分类效果不好

所以用gamma和beta来缩放, 防止过于线性化, gamma和beta作为训练的参数

后向传播做gamma和beta的偏导

## 目标函数的选择

1. ### 可加正则项(Regulation Term)

   $$
   L(W) = F(W) + R(W)
   = 1/2 * (\sum_{i=1}^{batch_size}||y_i - Yi|| + \beta\sum_k\sum_lW_{k,l}^2)
   $$

   

2. ### 分类问题

   - SoftMax
     $$
     q_i = \dfrac{e^{z_i}}{\sum_{j=1}^N{e^{z_j}}}
     $$
     
- Cross_Entropy
     $$
     定义目标函数E=-\sum_{i=1}^np_i\cdot log(q_i)
     $$
     

## 参数更新策略

### SGD的问题

-  (W,b)的每隔分类梯度绝对值有大有小, 一些情况下, 优化路径会变成Z字形状
- 过于随机, 上次和下次用的Batch完全不同, 造成优化的方向随机

解决各个方向梯度不一致的问题

### AdaGrad

- 每一个梯度做均值
- 长期以来所有梯度求均值
- 越来越大, 造成前面lr大, 后面小

### RMSProp

- 添加一个$\rho$, 确定以前和现在梯度的比例

解决梯度随机性问题

## Momentum

前一次计算结果影响后面的方向

同时两个问题

### Adam

- 规整梯度分量
- 梯度下降方向相对平滑
- 增加$\rho_1 = 0.9, \rho_2 = 0.999$

## 总结

	- BN比较好用, SGD即可
	- 不用BN, 要变其他参数
	- AdaGrad, RMSProp, Adam后期比较慢, 可以采取提高学习率的方法来补偿

# 二十六.深度学习_.数据库准备

深度学习是大数据场景下最好的方法

## 多层神经网络的优势:

- 基本单元简单, 容易扩展
- 训练测试并行性好
- 来源于人脑仿生, 多个学科都有兴趣

## 多层神经网络劣势:

- 数学不漂亮, 只能局部极值
- 不可解释, 参数与实际任务关联性模糊
- 可调整的参数很多
- 训练复杂的网络, 需要大量的训练样本

## 数据库介绍

Mnist: 手写数字数据库(LeCun)

- 0-9
- 60000训练,
- 10000测试
- 28x28黑白图像

ImageNet:(Fei-fei Li)

- 1000类, 100万张(2009), 目前2W类, 1000W张图片
- 正常图片大小, 像素几百x几百
- WORDNET结构, 拥有多个Node,  一个Node至少有500个对应物体\
  - 动物节点->猫狗->xxx
- 多个人 人工分类

# 二十七.深度学习_自编码器

Auto Encoder

沉寂期

- 小规模数据集比起SVM没有优势

- SVM理论比较完备

三个人

- Yann LeCun
- Geoffrey Hinton
- Yoshua Bengio

2006年深度学习七十年, Hinton在Science发文, 提出自动编码机(Auto-Encoder)的方法, 部分解决网络参数初始化的问题

自编码器:解决(W, b)参数初始化问题, 比如训练网络

X->Layer1->Layer2->Layer3->....LayerN->Y

先训练这个网络X->Layer1->X

比如X是[6, 1]的输入, Layer1为3个神经元, 输出为 (6,1)的输出, 输出也为X 

然后训练这个网络, 得到W1 = 6 x 3, b1 = 3, W2 = 3 x 6, B2 = 6

训练完成后, 只需要W1, B1 , 丢弃掉W2, B2, 说明W1, B1保留了X的主要功能, 通过W2和B2可以恢复回来

训练好第一层以后, 固定第一层, 同样的方法训练第二层的W2, B2

训练完成后, W1, B1, W2, B2...就是W,B初始值

最后用BP对网络进行微调

# 二十八.深度学习_卷积神经网络(LeNet)

Convolutional Neural Network

一句话讲: **由手工设计卷积核变成自动学习卷积核**

傅里叶变换$F(j\omega) = \int_{-\infty}^{+\infty}f(t)e^{-j\omega t} dt$

$e^{-j\omega t}$就是卷积核, 作用就是乘起来然后相加

图像处理常用的卷积核 - 人为设计

- Gabor Transform

卷积神经网络使用大量样本学习卷积核

## 术语定义

32x32x3图像

- Width(32)
- Height(32)
- Channel(3)

Tensor: 高维长方体的数据

卷积核(Convolution Kernel): 5x5x3(weight x height x channel)

特征图(Feature Map): 经过卷积后的结果

X1 X2 X3

X4 X5 X6  x    [[W1, W2], [W3, W4]] + [b1, b2, b3, b4]

X7 X8 X9     

Stride: 步长

图像:[5,5], 卷积 [2,2], 步长[1,1], 特征图[4,4]

图像:[5,5], 卷积 [2,2], 步长[2,2], 特征图[2, 2]

图像:[M,N], 卷积 [m,n], 步长[u,v], 特征图[?, ?]

## 特征图长宽计算

$$
\begin{align}
&点_1: 1 \sim m \\
&点_2: 1 + u \sim m + u \\
&点_k: 1 + (k - 1)u \sim m + (k - 1)u \\
&m + (k - 1)u \leq M \\
&则 k <= \dfrac{M - m}{u} + 1
\end{align}
$$

特征图大小(K, L)
$$
\begin{align}
&K = \dfrac{M - m}{u} + 1 \\
&L = \dfrac{N - n}{v} + 1 \\
\end{align}
$$
会导致部分数没有参加运算, 加入Padding补零

## Padding

[5,5]添加padding[1,1], 然后卷积[2,2], stride=2, 结果为[3,3]

Stride=1, 最多Padding为7 x  7

[32,32] * [5,5], stride=1, 

特征图: (32 - 5) / 1 + 1 = 28

## 多个卷积核

- 使用6个卷积核, 产生6个特征图
- 六个特征图, [28, 28, 6]
- 要学习的参数
  - 5 x 5 x 3 = 75(每隔卷积核 )
  - 6 x 75 = 450个参数
  - 每隔卷积有一个偏置

## 共享权重(Weight Sharing)

相当于多层神经网络, 共享权重

![image-20200207201230950](ZJU_ML.assets/image-20200207201230950.png)

![image-20200207201248322](ZJU_ML.assets/image-20200207201248322.png)



## LeNet结构

![img](ZJU_ML.assets/1351564-20180827204056354-1429986291.png)

1. 输入数据: 32 x 32 x 1图像

2. 第一层卷积层: 6个5x5x1卷积, 得到6个28x28的特征图

   (32 - 5) / 1 + 1 = 28

   参数个数: (5 x 5 + 1) x 6 = 156

3. 第二层SubSampling Layer: 将28x28的图每四个点抽样成一个点, 输出14x14的特征图

   参数个数:  0

4. 第三层卷积层: 16个5x5x6的卷积层, 输出16个10x10的特征图

   参数个数: (5x5x6+1) x 16

5. 第四层SubSampling Layer: 将10x10采样成5x5

   参数个数: 0

6. 第五层为全连接层: 输入: 5x5x16, 输出120

   参数个数: (5  x 5 x 16 + 1)  x 120

7. 第六层为全连接层: 输入120, 输出84

   参数个数: (120 + 1)  x 84

8. 第七层为全连接层: 输入84, 输出10

   参数个数: (84 + 1)  x 10

9. 输出结果在做SoftMax + Cross_Entropy

10. 每一层后面都要做ReLU

11. 主要的参数都在全连接层, 要加速要在卷积层;要减少Memory, 要优化全连接层

# 二十九.深度学习_卷积神经网络(AlexNet)

![img](ZJU_ML.assets/1351564-20180827231301025-1617508598.png)

- 类似LeNet

  ## 改进

- 使用ReLU 替代sigmoid或tanh, 网络收敛速度更快. 神经元多的时候使用ReLU

  - 每次激活的神经元较少, 收敛性更好
  - 大于0的时候导数等于1, 避免了深层网络情况下sigmoid和tanh不能往前传的问题

- 降采样操作改成池化(Pooling)

  - LeNet是Average SubSampling, AlexNet使用Maximum SubSampling
  - LeNet不重叠, AlexNet可以重叠
  - LeNet, BP的时候, Average的时候, 除以个数, 往前传递
  - AlexNet, 后向传播的时候, Max Polling, 只传梯度到最大值
  - 为什么有效果
    - 降采样 + 非线性操作
    - Pooling后的参数值至于某一个有关, 每一层只有某些神经元被激活, 防止模型变化太大

- 随机丢弃(DropOut)

  - 随机的丢弃一定比例的神经元
  - 每次训练的网络都不一样, 丢掉的神经元不一样
  - 设定给一个$\rho$
  - 保留$1-\rho$
  - 测试流程要用完整的网络结构, 所有的(W, b)都要乘以$1-\rho$
  - 能让不收敛的网络加快收敛, 每层只有某些神经元被激活
  - 网络结构不确定,相当于同时训练一大堆网络, 最后再把结果平均

- 增加训练样本

  - 图片翻转
  - 256x256的图片随机选取224x224的片段
  - 还可以引入噪声, 120W张 -> 1亿张

- 用GPU加速训练过程

  - 2片GTX580加速
  - 时间缩短数十倍

- ImageNet中TOP1获得37.5%的错误率, 高过第二名8%

  ## 层结构

- Input: => 227x227x3

- Conv1, 96个11x11 at stride=4, => 55 x 55 x 96

- Max Pool1: 3x3, stride=4, => 27 x 27 x 96

- Norm1, => 27 x 27 x 96

- Conv2, 256个5x5, stride=1, pad=2, =>  27 x 27 x 256

- Max Pool2: 3x3, stride=2, 13x13x256

- Norm2 => 13x13x256

- Conv3, 384 3x3, stride=1, pad=1, => 13 x 13 x 384

- Conv4, 384 3x3, stride=1, pad=1, => 13 x 13 x 384

- Conv5, 256 3x3, stride=1, pad=1, => 13 x 13 x 256

- Max Pool3, 3x3, stride=2, =>6 x 6 x 256 = 9216

- FC6, 9216 x 4096, => 4096

- FC7, 4096 x 4096, => 4096

- FC8, 4096 x 1000, => 1000

- 大约 60million 个参数；

- 使用 ReLU 作为激活函数。

# 三十.深度学习\_编程工具_Caffe_TensorFlow

- ## Caffe

  - UC Berkeley
  - Caffe2(Facebook)
  - for CNN
  - 适合工业
  - 需要修改源码, 调整细节
  - 三种方法
    - 命令行接口
      - 图片转换
        - convert_imageset -resize_width=28 -resize_height=28 training.txt train_lmdb
        - convert_imageset -resize_width=28 -resize_height=28 testing.txt testing_lmdb
      - mnist_train_lmdb: 计算均值
      - caffe_train --solver xxx.prototxt:训练
      - lenet_solver.prototxt
        - net: 设定net
        - test_iter
        - test_interval
        - base_lr
        - momentum: 0.0
        - weight_decay
        - lr_policy(gamma, power)
        - display
        - max iter
        - snapshot: 每多少个保存一次
        - snapshot_prefix
        - solver_mode: GPU/CPU
        - type:  RMSProp
        - rms delay: 0.98
      - lenet_train_test.prototxt
        - layer
          - name
          - type: Convolution/Polling/SoftmaxWithLoss
          - top/bottom
          - param
            - lr_mult
          - convolution_param
            - num_output
            - kernel_size
            - stride
            - weight_filler
            - bias_filter
          - include
            - phase: TRAIN
    - Python接口
    - Matlab接口

- Torch -> PyTorch(Facebook)

- Theano -> TensorFlow

- Paddle

- CNTK

- MXNet

# 三十一.深度学习_流行的网络结构

## TOP5 错误率

AlexNet: 8 layer, 16.4%

VGG: 19 layer, 7.3%

GoogleNet: 152 layers, 6.7%

ResNet: 3.57%

计算量和识别率的比较

## VGGNet

2个3x3的卷积叠加替代7x7, 

- 大概可以替代7x7

- 参数更少, 参数比例: 18:49
- Reception Field

## GoogLeNet

- 22层
- Inception结构: 1x1, 3x3, 5x5的小卷积核组合, 替代大卷积核
- 500W参数
- 6.7% TOP5 Error

## ResNet

- 152层
- 3.57% TOP5 Error
- 增加前向机制, 将前面的层获得的特征图作为监督项输入到后面层, 可以快速收敛
- 训练浅层网络比深层网络好
- 既然浅层网络比深层网络好, 直接把20层加到后面
- 可以收敛的情况下, 越深的网络效果越好

# 三十二. 深度学习_卷积神经网络的应用

## 人脸识别

- 4000人
- 4000万张人脸
- LFW数据集
- DeepFace网络(97.52%)
- DeepID网络(99.15%)
- 真人识别的水平: 85%
- LFW(0.992)
- RK3288 20ms/帧
- 更高的识别率
  - 实际场景更高识别率
  - 卷积用硬件实现

## 身份证识别

- WebFace数据集
  - 一万个人
  - 人脸检测->人脸关键点检测->对齐裁剪
  - 检测到关键点后,使用相似变换矩阵将人脸与预定义的标准形状对齐
- 网络结构:改进后的ResNet
- 迁移学习
  - 把一个Domain的知识迁移到另一个Domain
  - 用外国人脸学习的经验在用亚洲人调优
  - 用亚洲人的经验在用身份证调优
  - 用AlexNet在水果识别上调优
  - AlexNet作为特征提取器
- 优化目标
  - L = Ls +L_lamba
  - 第一项是softmax  loss, 第二项是center loss
- SGD
- 应用
  - NIR Face picture
  - Face Detection
  - Face Alignment
  - Crop
  - Feature Extractor(14 layer CNN)
  - FC 160 -> ID verification
  - RK3288实现
- 人脸特征点检测
  - 输出一张图片, 得到特征点对齐
- 卷积神经网络压缩
  - 小的卷积核
  - 不重要的连接去掉
  - 放到嵌入式系统中
  - size减少8倍, FP介绍2%

# 三十三. Alpha GO介绍

https://github.com/Rochester-NRT/RocAlphaGo

深度增强学习

围棋规则

中国规则

1. 无气自提
2. 竞争全局同形
   - 每走一步, 必须与以前所有步的棋盘状态不一样
3. 地大者胜
   - 黑子要多7个字

# 三十四.Alpha_GO_围棋有必胜策略的证明

# 围棋有必胜策略

博弈论: 任意有限步结束的零和博弈有必胜策略

- 假设只有一步, 放上就赢, 或者放上就输, 有必赢策略
- 假设对N步成立, 要证明对N+1步也成立
  - 拆成N+1个N步的的游戏
  - N+1个游戏都有必胜的策略
    - 先走的胜, 我走
    - 后走的胜, 我后走
- 围棋是有限步的游戏
  - 任何一个点只有3个状态
  - 3 x 361中状态

## 策梅洛定理

在任何有限二人交替参与的没有运气成分的**完美信息**（perfect information）博弈中，要么有一方有必胜策略，要么双方有必不败策略（平局）。

# 三十五. 增强学习(Q_Learning)

Reinforcement Learning

## 与监督学习的区别

- 增强学习中数据没有标签, 只有奖励函数(Reward Function)
- 训练数据不是现成给定的, 而是由行为(Action)获得
  - 棋盘上的状态是由走的棋子确定
  - 开车的行为感知数据
- Action不仅影响后续训练数据获得, 也影响奖励函数
- 训练目的
  - 监督学习是学习一个映射
  - 增强学习是状态->行为的映射
    - 状态内部和外部的环境(汽车内部状态, 传感器获得的外部状态, 周围环境)
    - 希望采取的行为(向左向右, 加速减速)
    - 获取最大的奖励值(开车的目的)

## 监督学习的方法来用于强化学习

<<Reinforcement Learning an introduction>>

深度学习+增强学习 玩游戏

## 定义

$R_t$: t时刻的奖励函数值(最后赢了为1, 否则为0)

$S_t$: t时刻的状态(目前的棋盘状态)

$A_t$: t时刻的行为(下一个子放的位置)

# 假设

1. 马尔科夫假设
2. 下一个时刻的状态至于这一时刻状态以及这一时刻行为有关
3. 下一个时刻奖励函数只与这一时候的状态和行为有关

## MDP(Markov Decision Process)

1.  t=0, 环境有个初始状态$S_0 = p(S_0)$

   - 初始棋盘
   - 初始停车位置

2.  for t = 0:end

   - 选择行为$a_t$
   - 环境采样奖励函数: $r_t \sim R(. | S_t, a_t)$
     - 状态 + 行为 得到 奖励函数
   - 环境产生下一个状态$s_{t+1} \sim P(.|S_t, a_t)$
   - 智能体获得奖励函数$r_t$和下一个状态$S_{t+1}$

   我们需要学习一个策略Policy $\Pi^*$, 状态到行为的映射, 使得最大化积累的奖励

## 待优化目标函数

Gamma是一个衰减项, 1<gamma<1, 最前面的奖励最大
$$
G_t = R_{t+1} + \gamma R_{t+2} + ... = \sum_{k=0}^\infty\gamma^kR_{t+k+1}
$$
已知的函数
$$
R_s^a = E[R_{(t+1)|S_t = s, A_t = a}]
$$
求$\Pi(S_t, a_t) = P(A_t|S_t)$在$S_t$状态下$A_t$的取值

根据决策机制(Policy), 获得路径

$s_0, a_0, r_0, S_1, a_1, r_1, ...$

- 估值函数

  - 衡量某个状态最终获得多少累计奖励的函数

  - $$
    V^\pi(s) = E[\sum_{t\ge0}\gamma^tr_t|s_0=s, \pi]
    $$

  - 

- Q函数

  - 衡量某个状态下采取某个行为后, 最终能类似的奖励函数

  - $$
    Q^\pi(s) = E[\sum_{t\ge0}\gamma^tr_t|s_0=s,a_0=a,\pi]1
    $$

- 关系
  $$
  V^\pi(s) = \sum_{a\in A}P(a|s)Q^\pi(s, a)
  $$
  所有的a的变化加起来就是$V^\pi$

$$
V^\pi(S) = E_\pi()
$$

- 某些情况下选择一个随机的算法

==TODO==

- 使用DNN来模拟$Q^*(s, a; \theta) \approx Q^*(s, a)$
- $\theta$是参数

## 劣势

- 状态数或者行为较多时, 难以收敛
- Reward时最后, 不需要中间每一步计算

# 三十六.增强学习_Policy_Gradient

==TODO==

# 三十七.增强学习_Alpha_GO

==TODO==

# 三十八.特征提取_主成分分析

## 特征提取与特征选择(Feature Extraction and Selection)

- 特征提取
  - 主成分分析(Principle Component Analysis) - PCA
  - 1947
- 特征选择
  - 自适应提升算法(AdaBoots)
  - 1995

## 特征选择问题

- 有一串向量${X_1, X_2, \cdots, X_p}$

- 其中$X_i = {X_{11}, X_{12}, \cdots, X_{1n}}$

- 每一个$X_i$输入$C_1$或者$C_2$

- 问题: N个维度有冗余
- 如果从N个维度中选取M个维度(M < N), 使得识别率最高

## 特征提取问题

- N个维度${X_{i1}, X_{i2}, ..., X_{in}}$
- 构造$f_1(X_{i1} \sim X_{in}),f_2(X_{i1} \sim X_{in}), \cdots, f_m(x_{i1} \sim x_{in})$
- M  < N
- 充分保留特征的信息
- NN就是一个特征提取

## PCA - 主成分分析

构造一个A, b, 使得
$$
Y = AX + b\\
A \sim (M \times N) \\
X \sim (N \times 1) \\
Y \sim (M \times  1) \\
b \sim (M \times  1) \\
将X从N\times1的向量转为M\times1的向量
$$
可以将PCA看做只有一层的, 有M个神经元的神经网络

X是没有标签的, 可以使用自编码器做M -> M x N -> N x M -> M的方法来求出来A和b

## PCA算法

寻找使方差最大的反向, 并在该方向上投影

举例: N=2, M=1, 二维坐标的点投影到一维的线上

将Y = AX + b 改造, $b = -A\bar X$
$$
\begin{cases}
Y = A(X - \bar X) \\
\bar X = E(X) \\
\bar X = \dfrac{1}{p}\sum_{p=1}^{p}X_p
\end{cases}
\\
---------------\\
\begin{align}
Y \sim (M \times  1) \\
A \sim (M \times N) \\
X \sim (N \times 1) \\
\bar X \sim (N \times  1) \\
\end{align}\\
---------------\\
$$
A写成行向量的形式,  每隔$a_i$的维度是N, 每个$a_i$是一个投影的方向
$$
A = 
\left[
\begin{matrix}
a_1\\
a_2\\
\cdots\\
a_M
\end{matrix}
\right]
$$

$$
Y = 
\left[
\begin{matrix}
a_1\cdot(X - \bar X)\\
a_2\cdot(X - \bar X)\\
\cdots\\
a_M\cdot(X - \bar X)\\
\end{matrix}
\right]\\
 a_i \sim 1 \times N\\
 X,\bar X \sim N \times 1\\
 所以a_i \times (X - \bar X)是一个数字
$$

假设训练样本有${X_i}, i \in 1 \sim P$
$$
Y = 
\left[
\begin{matrix}
a_1\cdot(X_i - \bar X)\\
a_2\cdot(X_i - \bar X)\\
\cdots\\
a_M\cdot(X_i - \bar X)\\
\end{matrix}
\right] 
= 
\left[
\begin{matrix}
y_{i1}\\
y_{i2}\\
\cdots\\
y_{iM}\\
\end{matrix}
\right]
(i = 1 \sim p)
$$


目标最大化: $\sum_{i=1}^P(y_{i1 - \bar y_{i1}})^2$

## PCA算法总结

1. 求协方差矩阵$\Sigma$

2. 求$\Sigma$的特征值从大到小排序($\lambda_1,\lambda_2, \lambda_3, ...$)

   对应的特征向量$(a_1^T, a_2^T, a_3^T)$

3. 归一化所有$a_i$, 使得$a_i a_i^T = 1$

4. $$
   A = 
   \left[
   \begin{matrix}
   a_1\\
   a_2\\
   \cdots\\
   a_M
   \end{matrix}
   \right]
   $$

5. 降维 $Y = A(X - \bar X), i \sim (1-p)$

N维的矢量转为M维的矢量(M < N)

SVD算法(Singalar Value Decomposition) 

## PCA在人脸识别的应用

与目前的DNN差距比较大, PCA相当于只有1层的神经网络

$Y= A(X - \bar X)$

X是128x128维的一个列向量

A是(128x128, 100)的维向量

Y是100维的向量

采用最近邻或者SVM去识别

$\bar X$ 是平均脸

$a_1, a_2,..., a_m$是特征脸(128, 128) - EitenFace

最大的$\lambda$是最有效的识别特征

## 第二个识别试验

使用WEBFACE数据, DNN最后一层产生320维的特征向量

- 用320维的特征向量用KNN做识别
- 320维数据用PCA降维到50维再做识别, 较好
- 320维数据用PCA降维到36维再做识别, 更好

# 三十九.特征选择_自适应提高

