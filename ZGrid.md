ZGrid is a collection of methods to create and use a grid in unity that can hold <T> types

Example:
```
using UnityEngine;
using ZUtility.Unity;

public class ExampleGrid : MonoBehaviour
{
    int width = 10, height = 10;
    float cellSize = 12f;
    Vector3 gridOrigin = Vector3.zero;
    ZGrid<int> newGrid;

    void Start()
    {
        newGrid = new ZGrid<int>(width, height, cellSize, gridOrigin);
    }
}
```
[DrawDebugGrid](https://github.com/SamuelZelenka/ZUtility/wiki/ZGrid.DrawDebugGrid())

[GetValue](https://github.com/SamuelZelenka/ZUtility/wiki/ZGrid.GetValue)

[SetValue](https://github.com/SamuelZelenka/ZUtility/wiki/ZGrid.SetValue)

