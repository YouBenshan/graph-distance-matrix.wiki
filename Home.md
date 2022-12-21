# 背景
在图数据结构Graph中，Dijkstra是计算顶点之间最短路径和最短距离的最基础的算法。在此算法基础上，为了达到更高的计算性能，更多的算法，比如A*， Highway-Hierachies(HH)， Contraction-Hierachies(CH)等算法被提出。

比如CH算法，在百万级别顶点和边的图中，能够达到每秒几千次顶点间距离的计算。但在一些场景下，需要更高的计算性能，获取10K级别顶点之间的距离矩阵。仅仅依靠CH算法，需要千秒级别的计算时间。当需要计算时间在1秒甚至100ms以下时，CH等算法将无法胜任。

# 目标
演示在有限时间完成10K*10K的距离矩阵的计算。如果限制搜索的最远距离范围，性能更高。
    
测试数据选取Colorado路网对应的有向图，包含435K顶点1M边；数据来自于[9th DIMACS](http://www.diag.uniroma1.it/~challenge9/download.shtml)。
Benchmark                        Mode  Cnt    Score    Error  Units
LiteMatrixBenchmark.WithMax100K  avgt   10   58.708 ± 45.051  ms/op
LiteMatrixBenchmark.WithoutMax   avgt   10  776.676 ± 75.316  ms/op
(MataBook13：Windows, Intel i7-8565U, 8G Mem, JVM XMX=2G)

算法采用Java实现，为了方便演示API, 使用Spring boot 实现Rest接口；**程序现在部署Azure测试用b2容器实例中：200acu+3.5g内存；受限于网络和计算资源，请求会有所延迟**，但不影响需要评估的亿次距离计算量级。

# 接口说明
path: /{Result-Type}/{Input-Type}/{Graph-Type}
* Result-Type: matrix/sum, 决定返回值的内容。
  1. matrix: 

      结果为二维矩阵array[start-length][end-length]，array[i][j]=第i个起点到第j个终点的距离。
      
      为了避免大矩阵带宽损耗，起点个数和终点个数被限制在100个。
  2. sum: 
    
        矩阵中所有值的和，结果为long型。
    
        起点个数和终点个数被限制在10000个。

* Input-Type：normal/simple， 决定url-parameter中起点和终点数组的表示形式。
    1. normal：
            
        要求起点和终点的输入参数(starts, ends)以数id的数组形式；
    2. simple：
    
        为了方便测试大数组的输入，起点和终点的数组的表示形式是声明第一个值（startFirst，endFirst）的id, 以及连续id长度（startLength, endLength）;

* Graph-Type: SMALL/CITY, 决定计算使用的图。
    1. SMALL: 
            
        为了方便理解，刻意做了一个只有5个顶点的的有向图演示效果，通过/gr/small下载gr文件
    2. CITY:
            
        Colorado路网对应的有向图,通过/gr/city下载gr文件

    其他参数：
        max: 距离最大值。
            当距离>max时，停止搜索，直接赋值Integer.MAX_VALUE（2，147，483，647）；
    
* 其他说明：
    1. 距离特殊值：
        
        当顶点不连通时，距离值=Integer.MAX_VALUE；
        
        当设置max，并距离值>max时，距离值=Integer.MAX_VALUE；
    2. gr文件：
           
        一种文本文件，数据行类似“a 1 2 1”； 对应“数据行标识 边的起点id 边的终点id 边的权重”

# 体验API
## 从小图开始：
1. 下载小图small.gr: https://graph-distance-matrix.azurewebsites.net/gr/small; 此图按照顶点id顺序依次双向连接，并赋予不同的权重值
2. 查看矩阵结果：
    数组常规输入：https://graph-distance-matrix.azurewebsites.net/matrix/normal/SMALL?starts=1,2&ends=2,3,4
    
    数组简单输入：https://graph-distance-matrix.azurewebsites.net/matrix/simple/SMALL?startFirst=1&startLength=2&endFirst=2&endLength=3
3. 查看求和结果：
    数组常规输入：https://graph-distance-matrix.azurewebsites.net/sum/normal/SMALL?starts=1,2&ends=2,3,4
    
    数组简单输入：https://graph-distance-matrix.azurewebsites.net/sum/simple/SMALL?startFirst=1&startLength=2&endFirst=2&endLength=3
        以上2&3的四次请求，其核心计算过程是一致的。
    
## 体验城市级别大图：
1. 下载城市gr数据文件:https://graph-distance-matrix.azurewebsites.net/gr/city
2. 查看矩阵和求和结果：把上述“SMALL”替换成“CITY”；
    
    程序本身不要求起点/终点数组id值连续，求和会增加一步计算量。但为了方便验证10K*10K级别的距离矩阵场景，可以使用数组简单输入，求和结果输出，比如：https://graph-distance-matrix.azurewebsites.net/sum/simple/CITY?startFirst=1&startLength=10000&endFirst=100000&endLength=9000
3. 体验max:https://graph-distance-matrix.azurewebsites.net/sum/simple/CITY?startFirst=1&startLength=10000&endFirst=100000&endLength=9000&max=200000