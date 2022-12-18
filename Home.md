# 背景
    在图数据结构Graph中，Dijkstra是计算顶点之间最短路径和最短距离的最基础的算法。在此算法基础上，为了达到更高的计算性能，更多的算法，比如A*， Highway-Hierachies(HH)， Contraction-Hierachies(CH)等算法被提出。
    比如CH算法，在百万级别顶点和边的图中，能够达到每秒几千次顶点间距离的计算。但在一些场景下，需要更高的计算性能，获取10K级别顶点之间的距离矩阵。仅仅依靠CH算法，需要千秒级别的计算时间。当需要计算时间在1秒甚至100ms以下时，CH等算法将无法胜任。

# 目标
    演示以秒级以下的计算时间，10K*10K的距离矩阵的计算。如果限制搜索的最远距离范围，性能能提高到100ms以下。
    为了节省云计算资源，选取Colorado路网对应的有向图，包含435K顶点1M边；数据来自于[9th DIMACS](http://www.diag.uniroma1.it/~challenge9/download.shtml)。
    算法采用Java实现，为了方便演示API, 使用Spring boot 实现Rest接口；程序部署2c4g的普通计算容器中。

# 接口说明
    path: /{Result-Type}/{Input-Type}/{Graph-Type}
    Result-Type: matrix/sum, 决定返回值的内容。
        matrix: 
            结果为二维矩阵array[start-length][end-length]，array[i][j]=第i个起点到第j个终点的距离。
            为了避免大矩阵带宽损耗，起点个数和终点个数被限制在100个。
        sum: 
            矩阵中所有值的和，结果为long型。
            起点个数和终点个数被限制在10000个。
    Input-Type：normal/simple， 决定url-parameter中起点和终点数组的表示形式。
        normal：
            要求起点和终点的输入参数(starts, ends)以数id的数组形式；
        simple：
            为了方便测试大数组的输入，起点和终点的数组的表示形式是声明第一个值（startFirst，endFirst）的id, 以及连续id长度（startLength, endLength）;
    Graph-Type: SMALL/CITY, 决定计算使用的图。
        SMALL: 
            为了方便理解，刻意做了一个只有5个顶点的的有向图演示效果，通过/gr/small下载gr文件
        CITY:
            Colorado路网对应的有向图,通过/gr/city下载gr文件

    其他参数：
        max: 距离最大值。
            当距离>max时，停止搜索，直接赋值Integer.MAX_VALUE（2，147，483，647）；
    其他说明：
        当顶点不连通时，距离值=Integer.MAX_VALUE；