辅助枚举，指示拼图是否混乱 
public enum PuzzleState
    {
        /// <summary>
        /// 有序
        /// </summary>
        Original = 0,
        /// <summary>
        /// 混乱
        /// </summary>
        Confusion = 1
    }

Puzzle类
        继承IPuzzle接口，这个类比较简单。

        属性定义：
        public int HangShu { get; private set; }//行数
        public int LieShu { get; private set; }//列数
        public int Total { get; private set; }//拼图总块数
        public int mnPosition { get; set; }//mn当前位置
        public int[] Items { get; private set; }//拼图数组
        public long NiXu { get; set; }//数组逆序数
        public PuzzleState State { get; set; }//状态 

        方法：
          1.构造函数
            public Puzzle(int hangshu ,int lieshu)

          2.交换位置，不对拼图状态做任何更新
            public void Swap(int empty, int entity)
            public void Swap(Swap swap)
         
          3.交换位置，更新逆序数和拼图的状态
            public void SwapAction(int empty,int entity)
            public void SwapAction(Swap swap)

          4.计算逆序数
            public long RetryNiXu(int[] array)
            public long RetryNiXu()

          5.矫正，重置mn的位置
            public int MnPosition()
            
