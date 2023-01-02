# Background
In the Graph data structure, the Dijkstra is the most basic algorithm for calculating the shortest path and shortest distance between vertices. In order to achieve better computing performance, many algorithms, such as A*, Highway-Hierachies(HH), contract-Hierachies (CH) and others have been proposed based on the Dijkstra.
For example, the CH algorithm calculate the distance between vertices thousands of times per second in a graph with millions of vertices and edges. However, in some scenarios, higher thoughput is needed to calulate the distance matrix between 10K*10K vertices, in less than 1 second or even 100ms. It takes kilo-second using the CH algorithm.

# Objective
A demostration of calculating a distance matrix of 10K*10.
Performance is better if search range is given.
The test data is from the directed graph corresponding to Colorado road network, including 435K vertices with 1M edges.[9th DIMACS](http://www.diag.uniroma1.it/~challenge9/download.shtml).

<img width="411" alt="1671593415222" src="https://user-images.githubusercontent.com/3182104/208814153-9efc34af-8cba-4af9-9fce-4a2a03d7a772.png">

(MataBook13：Windows, Intel i7-8565U, 8G Mem, JVM XMX=2G)

The algorithm is implemented in Java. Spring boot is used to implement Rest interface. ** Application is now deployed in Azure test b2 container instance: 200acu+3.5g RAM; Due to network and computing resources, the request latency is high **.

# API Description
path: /{Result-Type}/{Input-Type}/{Graph-Type}
* Result-Type: matrix/sum, the returned content type.
  1. matrix: 

      The retruned content is a 2d matrix array. array[i][j]=distance for vertex i to vertex j.
      
      To save network bandwidth, the max count of start vertxt and end vertex is limited to 100.
  2. sum: 
    
        Sum all the elements in the matrix. The type is long.
    
        The max count of start vertxt and end vertex is limited to 10000.

* Input-Type：normal/simple， start/end vertex array type in the url-parameter.
    1. normal：
            
        vertet array (named starts/ends in url-parameter) is defined as ids array.
    2. simple：
    
        For testing a large array, vertex array is defined by xFirst and xlength. the xFirst(startFirst/endFirst) means the first vertex id. And xLength(startLength/endLength) meanns the the continous length of array.

* Graph-Type: SMALL/CITY, the Graph to traversal.
    1. SMALL: 
            
        A small simple graph with only 5 vertex. Download the gr file by /gr/small.
    2. CITY:
            
        A graph of Colorado Road netwrok. Download the gr file by /gr/city.

    Other parameter in URL：
        max: max distance to traversal.
            Stop searching when the distance>max, and the result value=Integer.MAX_VALUE（2，147，483，647）.
    
* Other Description:
    1. Spacial value:
        
        If the 2 vertex is disconected, the result=Integer.MAX_VALUE；
        
        If the max is given, and distance>max，the result=Integer.MAX_VALUE；
    2. gr file：
           
        A text file, data row likes "a 1 2 1", means "data-row-flag start-vertex-id end-vertex-id weight-of-edge".

# Test API
## start from the SMALL graph：
1. download small.gr: https://graph-distance-matrix.azurewebsites.net/gr/small; 
2. test Matrix result type：
    Normal array input：https://graph-distance-matrix.azurewebsites.net/matrix/normal/SMALL?starts=1,2&ends=2,3,4
    
    Simple array input：https://graph-distance-matrix.azurewebsites.net/matrix/simple/SMALL?startFirst=1&startLength=2&endFirst=2&endLength=3
3. test Sum result type：
    Normal array input：https://graph-distance-matrix.azurewebsites.net/sum/normal/SMALL?starts=1,2&ends=2,3,4
    
    Simple array input：https://graph-distance-matrix.azurewebsites.net/sum/simple/SMALL?startFirst=1&startLength=2&endFirst=2&endLength=3
        The 4 requests in 2&3 are the same.
    
## test CIYT graph：
1. download gr file: https://graph-distance-matrix.azurewebsites.net/gr/city
2. test Matrxi and Sum result type:replace "SMALL" to "CITY" in the URLs above；
    
    Because of hardness of input and out a large matrix, it use Sum result type and Simple input type. Continous is not MUST for the id array of start/end vertex. It's only for the easy input. And the Sum operation take extra calculation. Test a large start/end vertex：https://graph-distance-matrix.azurewebsites.net/sum/simple/CITY?startFirst=1&startLength=10000&endFirst=100000&endLength=9000
3. test max:https://graph-distance-matrix.azurewebsites.net/sum/simple/CITY?startFirst=1&startLength=10000&endFirst=100000&endLength=9000&max=200000