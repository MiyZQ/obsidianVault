
### 配置过程

先安装 Ninja、Compiler：
```bash
sudo apt update
sudo apt install -y ninja-build build-essential cmake ccache
```

安装 clangd 插件，再克隆 clangd-ascend 仓库并构建：
```bash
# 克隆仓库
git clone https://github.com/deepseek-ai/clangd-ascend.git
cd clangd-ascend

# 构建 clangd
./scripts/build-clangd.sh
./scripts/release.sh
```

> [!Attention]
> 在 AArch64 下 clangd-ascendc 静态编译会出问题，在构建之前先去找到 build-clangd.sh 搜索 static，将这三处命令注释掉再构建

执行下面命令来配置 config.yaml 以匹配所有 asc 文件
```bash
echo $ASCEND_HOME_PATH

./install.sh --user --package dist/ascend-clangd-aarch64.tar.gz --cann-path <ASCEND_HOME_PATH>
```

随后在 VSCode 的 settings 中添加
```json
{
  "clangd.path": "/home/<USER_NAME>/.ascend-clangd/bin/clangd"
}
```

> 这里需要打开远程的 settings，在 VSCode 命令行中输入 Preferences: Open Remote Settings

随后重启 LSP

### 问题解决

#### dcci 未识别
包含头文件 kernel_operator.h 报错
```
In included file: no member named 'dcci' in namespace '__cce_scalar'; did you mean simply 'dcci'
```

可以选择在 cce_intrinsic_stubs.h 全局 dcci 声明后加
```cpp
namespace __cce_scalar {
	using ::dcci;
}
```
后重新打包安装 clangd-ascend
