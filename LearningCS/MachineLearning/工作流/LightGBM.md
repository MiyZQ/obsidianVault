
> 查阅文档见 [LightGBM](https://lightgbm.readthedocs.io/en/latest/index.html)
> 安装 `pip install lightgbm`

使用 LightGBM 时，数据预处理只需进行 Categorical Values，因为此模型支持输入 NaN 值，而且为树模型；LightGBM 拥有比单热编码更好的编码处理：

对于 int32 型数据，LightGBM 会将负数当作 NaN 值，从 0 开始的值作为类别变量的编码，因此数据预处理应使用 Ordinal Encoding

### 预处理步骤
```python
cat = X.columns[X.dtypes == 'object']
ord_encoder = OrdinalEncoder(
	dtype=np.int32,
	handle_unknown='use_encoded_value',
	unknown_value=-1,
	encoded_missing_value=-1
).set_output(transform='pandas')

X[cat] = ord_encoder.fit_transform(X[cat])
Test[cat] = ord_encoder.transform(Test[cat])
```

### 建模
```python
model = lgb.LGBMClassifier(max_depth=6,num_leaves=8)
model.fit(X,y)
pred = model.predict(Test[X.columns])
```
