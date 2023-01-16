# 简易流程
1. 安装Python环境
2. 解压源码包
3. 初始化配置
4. 创建快捷方式
***

# 详细流程
## 1.安装Python环境
如果你的电脑上已安装Python，并已安装:
1. tcl/tk（用于显示窗口，必需）
2. pip（用于安装依赖库，若已安装可跳过，并跳过第3步）和PyLauncher（用于双击运行）组件
3. 已将Python添加至PATH变量（用于检测，若未添加可删除后续bat文件中用于检测的那一行继续安装）

则可直接跳至第2步继续安装。
### 1.1.下载Python安装包
从官网 https://www.python.org/downloads/windows 选择一个版本进行下载。

根据自己的系统进行选择：64位的点击`Download Windows installer (64-bit)`，32位或不知道的点击`Download Windows installer (32-bit)`。

注意：需选择3.7及以上的版本，否则可能导致无法运行。

提示：如果下载速度慢，可使用迅雷进行提速。
### 1.2.安装Python
1. 双击下载好的安装包打开。
2. 勾选左下角“Add python.exe to PATH”复选框，以将Python添加到PATH环境变量。
3. 点击“Install Now”即可一键安装。
4. 如果想改路径的话请跳过上一步，在勾选复选框后点击“Customize installation”。
5. 在“Optional Features”页面必须勾选的项目：pip,tcl/tk and IDLE,py launcher，其他的科室自己情况勾选。点击“Next”。
6. 在“Advanced Options”页面不要改动任何复选框，在下方输入框可以更改路径。点击“Install”。
7. 静待安装完成
## 2.解压源码包
1. 从本软件的发行页面（ https://github.com/BailPlus/bssenglish/releases ）下载最新版本的`Source Code (zip)`，并使用压缩软件解压到任意文件夹。
    注意：一定要将压缩包内的文件全部解压，不然会导致程序不能运行。
2. 创建你的安装目录（不懂的话，请在任意位置新建文件夹，并命名为`bssenglish`或其他名称），并右键复制（不要急着粘贴）。
3. 双击运行`Windows源码安装.bat`（现在没有这个文件，将在后期加入。如有急需，请联系开发者协助安装，或安装exe版本），会弹出一个控制台。根据提示右键粘贴，点击回车。等待控制台消失后安装完成。此时可以将解压后的文件删除。
    注意：请保证在“安装Python环境”进行完毕之后再运行这个bat程序，否则会出现“未检测到Python，请确保Python已安装。请按任意键继续”字样，无法安装。
## 3.初始化配置
双击解压后的`install_requires.py`文件，安装开始安装软件所需的依赖库。请密切留意控制台输出（窗口显示内容），若发现有红色字体，说明安装失败。请与开发者联系，或在issue页面（ https://github.com/BailPlus/bssenglish/issues ）提交bug。
