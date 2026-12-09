
**axis=0：**
	按列操作，对同一列元素进行运算，==消灭行保留列==，得到形状为(col,)

**axis=1：**
	按行操作，对同一行元素进行运算，==消灭列保留行==，得到形状为(row,)

> [!Important]
> pandas、numpy 中都可认为：
> axis 为将要被移除/压缩的维度

例子：
```python
matrix = np.array([
	[a,b,c],
	[d,e,f]
])
```

分别运算的结果：
```python
np.sum(matrix, axis = 0)
# [a+d,b+e,c+f] (3,)
np.sum(matrix, axis = 1)
# [a+b+c,d+e+f] (2,)
```