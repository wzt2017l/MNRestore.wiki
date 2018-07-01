       可以将起始位置和目标位置的相对方位分为16种，可以称ρ_1至 ρ_8为基本方位，ρ_9至 ρ_16为复合方位。
   如果你把起始到目标的连线看做向量，那么ρ_9至 ρ_16可以分解为两个基本方位。
如图：
![方位示意图](https://github.com/wzt2017l/MNRestore/blob/master/%E7%A4%BA%E6%84%8F%E5%9B%BE/%E5%9B%BE3.jpg)

   起始和目标的相对方位将决定移动拼图使用哪些移动策略。

   表1列出了ρ_9至 ρ_16的分解方式：
          
                        ρ_9=ρ_1+ρ_2	                        ρ_10=ρ_3+ρ_2
                        ρ_11=ρ_3+ρ_4	                ρ_12=ρ_5+ρ_4
                        ρ_13=ρ_5+ρ_6	                ρ_14=ρ_7+ρ_6
                        ρ_15=ρ_7+ρ_8	                ρ_16=ρ_1+ρ_8

   定义：(x-xmodn)/n-(C_(a_j )-C_(a_j ) modn)/n=Δr ，Δr  为行差。

   定义：xmodn-C_(a_j ) modn=Δc , Δc 为列差。

   定义：|Δr|-|Δc|=Δd , Δd 为行列差,即行差的绝对值减去列差的绝对值。
   
   下表列出了相对方位的代数关系

![方位1](https://github.com/wzt2017l/MNRestore/blob/master/%E7%A4%BA%E6%84%8F%E5%9B%BE/%E6%8D%95%E8%8E%B71.PNG)
![方位2](https://github.com/wzt2017l/MNRestore/blob/master/%E7%A4%BA%E6%84%8F%E5%9B%BE/%E6%8D%95%E8%8E%B72.PNG)

   方位枚举：

   /// <summary>
    /// 方位，顺时针旋转
    /// </summary>
   public enum Position
    {
        /// <summary>
        /// 原点
        /// </summary>
        Origin=0,
        /// <summary>
        /// 正上方
        /// </summary>
        Up,
        /// <summary>
        /// 右偏上
        /// </summary>
        UpGtRight,
        /// <summary>
        /// 上右
        /// </summary>
        UpEqRight,
        /// <summary>
        /// 上偏右
        /// </summary>
        RightGtUp,
        /// <summary>
        /// 正右
        /// </summary>
        Right,
        /// <summary>
        /// 下偏右
        /// </summary>
        RightGtDown,
        /// <summary>
        /// 右下
        /// </summary>
        RightEqDown,
        /// <summary>
        /// 右偏下
        /// </summary>
        DownGtRight,
        /// <summary>
        /// 正下
        /// </summary>
        Down,
        /// <summary>
        /// 左偏下
        /// </summary>
        DownGtLeft,
        /// <summary>
        /// 下左
        /// </summary>
        DownEqLeft,
        /// <summary>
        /// 下偏左
        /// </summary>
        LeftGtDown,
        /// <summary>
        /// 正左
        /// </summary>
        Left,
        /// <summary>
        /// 上偏左
        /// </summary>
        LeftGtUp,
        /// <summary>
        /// 左上
        /// </summary>
        LeftEqUp,
        /// <summary>
        /// 左偏上
        /// </summary>
        UpGtLeft
    }







