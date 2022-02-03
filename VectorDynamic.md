**VectorDynamic** provides a simple solution to add vectors into your project. It allows you to customize the length (as vector2 or vector3) with a few methods that revolve around interacting with other vectors.

# Construction
`new VectorDynamic(float[] values)` 

Creating a new VectorDynamic will use an array on creation, the amount of variables you put in that float array will determine what dimension it is. 3d has 3 values for example.
# Methods
## DistanceBetweenInArray
**Inputs:** VectorDynamic

takes the same length of another vector to return a float array, taking the distance of each VectorPoint.
Throws an InvalidOperationException when dimensions/lengths don't match.
```
float[] foo = new VectorDynamic(new float[] {2, 5}).DistanceBetweenInArray(new VectorDynamic(new float[] {3, 7})); // Should return 1 and 2
foreach (float i in foo) Console.WriteLine($"{foo} ");
```
## DistanceBetween
**Inputs:** VectorDynamic

takes the same length of another vector to return a float, representative of the two objects' length between each-other. Works even above 3rd dimensions. 
Throws an InvalidOperationException when dimensions/lengths don't match
```
Console.WriteLine(new VectorDynamic(new float[] {2, 5}).DistanceBetween(new VectorDynamic(new float[] {3, 7}))); // Should return 2.236068
```
## Indexer [int index]
X = 0, Y = 1, Z = 2, etc.
```
Console.WriteLine(new VectorDynamic(new float[] {2, 5})[0]);
```