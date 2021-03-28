# 介绍

千兆AFDX套件-模型配置和生成工具（以下简称“GAFDX”）是适合千兆AFDX网络研制过程中构建的MATLAB/Simulink TrueTime仿真模型、UPPAAL形式化模型、SPIN形式化模型的参数配置工具。基于.Net Core Avalonia开发，能够分别发布并工作于64位Windows（7/10）、Linux（GTK）、OSX操作系统上。

# 安装

在Linux和OSX操作系统上，GAFDX以绿色版可执行文件发布，在Windows上可选择发布为可执行安装文件（`.msi`或`.exe`）。

启动`gafdx-setup.msi`文件，按照安装向导的提示，即可将工具安装到适合的位置，并自动生成桌面快捷方式和启动栏快捷方式。

# 使用

在GAFDX的安装目录（或绿色版的发布目录）中可以看到`Log`、`Products`和`Templates`三个目录，其中`Log`目录用于记录运行时日志。另外，`ThirdParty`目录用于放置由模型开发者自行开发的配置工具，如TrueTime配置工具`TrueTimeTool.exe`。

注意，在Linux和OSX操作系统上，程序、以及其对链接库、目录、各类资源文件的访问可能需要`chmod`授权。

## DSL说明

`*.gafdx.metainf`是适合于某个工具的特定模型的替换规则与解释说明文件，形如：
```
【key1】    bool    解释说明文字
【key2】    string  解释说明文字
```
第一项，“替换键”是该项的唯一标识，约定以`【】`符号包围，并互不相同。

第二项，“类型标记”用于在工具中生成配置项，只支持`bool`（生成勾选框）和`string`（生成文本框）。

第三项，“解释说明文字”将在工具中生成对应配置项前的说明文字。

对于每个希望配置和生成的模型，都要在`Templates`下对应工具的目录中添加一个`*.gafdx.metainf`文件，并构建一个同名子目录放置模板文件。

## 示例

例如，在`Templates/UPPAAL`下添加一个`MySpecMod.gafdx.metainf`文件，并构建`Templates/UPPAAL/MySpecMod`子目录，将该模型的所有模板放入其中。

书写`MySpecMod.gafdx.metainf`文件，例如：
```
【BAG】     string  带宽分配间隔
【Lmax】    string  最大帧长
【token】   bool    交换机令牌桶流量控制
```

在`Templates/UPPAAL/MySpecMod`子目录下的模型文件中，保证相应的参数值位置书写为对应的`【key】`。

启动工具，可以发现在左侧的`UPPAAL`选项卡下，上方具有一个名为`MySpecMod`的子选项卡面板，其中包含三个配置项，分别是：
- 带宽分配间隔 文本框
- 最大帧长 文本框
- 交换机令牌桶流量控制 勾选框

为各项设置值后，点击下方的生成模型，若下方提示生成成功，则可以在`Products/UPPAAL/MySpecMod`子目录下找到所生成的全部模型文件。由于是UPPAAL模型，因此可以将其导入到指定版本的UPPAAL工具中使用。

# 卸载

在“添加和删除程序”中可以找到GAFDX，右键即可卸载。

注意，如果已经安装过GAFDX，再次安装会自动卸载计算机中的旧版本。