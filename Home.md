# Welcome to the Automation-scripts-for-Aegisub wiki!

These are a few scripts (plugins) that help you create your subtitles a little bit easier and accomplish complicated effects.

Wiki缓缓再完善，先鸽着

# Get Started

## How to download a script?
Method 1:  
Go to [release](https://github.com/zhang-changwei/Automation-scripts-for-Aegisub/releases) page and download the script(s) you want in the latest release.  

Method 2: (If you want to access the latest update)  
Click the `code` button on the Home page, download ZIP and then find the script(s) you want in the zip file.

## How to load a script?
Just copy the script to your autoload folder (the default directory is `C:\Program Files (x86)\Aegisub\automation\autoload`) and you will see the script option in the Automation Menu in Aegisub software.

## How to update a script?
Download the latest script(s) and overwrite the original one(s). Reboot the Aegisub software(or rescan the autoload directory in the software) and you have completed the update.

## Let's have a first try!
Script required: C Font Resize.lua  
step1: type `{\an5}example` in the AEG edit box.  
step2: click `Automation > C Font Resizing(Mocha Deshaking)`  
You will get: `{\fscx100\fscy100\an5}example` in the AEG edit box.  
You have successfully passed your first try, now you can explore more interesting functions of the scripts!





# Frequently Used Abbreviations and Nouns 
|name|description|
|--|--|
AEG | Aegisub the software  
FBF | frame by frame  
command | special effect command, including `\fs`, `\fscx`, `\fsp`, etc.
line | one line in the subtitle grid of Aegisub. You can present multiple lines simultaneously.  
tag | commands wrapped in the curly brackets. __Head tag__ is the tag in the beginning of one line, while __inline tag__ is the tag in the middle of one line. __Tail tag__ has no practical use, you can use it as comment.


# FAQ  
## Which Aegisub version should I choose?  
Aegisub 3.2.2 32bit recommended.  
The 3.2.2 32bit version has a high reputation for its stability, and it is also my environment, so that the scripts can undoubtedly work well under this version.  
The 3.3.0 version has some known issues. Don't use it.  
3.2.2 64bit version and r9214 version. They should work fine, but I haven't tested yet.  

## My script is dead after an update.
First, try again.  
Due to some reasons, scripts including `Picture Tracker & Effect` may crash after an update, the solution is as follows.  
step1: open the directory `C:\Users\HP\AppData\Roaming\Aegisub\`  
step2: delete the corresponding `xml` file and then reopen your aegisub software.  

# Contact Me
If you meet any problem, open an issue.  



# Scripts
## [Font Resize](https://github.com/zhang-changwei/Automation-scripts-for-Aegisub/wiki/Font-Resize)  
A script designed to minimize the shaking effect caused by the use of VSFilterMod.


# 1. C Font Resize
* Feature  
    Mocha 防抖  
* Usage  
    在Mocha Apply前使用  
    选中行(多行)运行即可
* Example  
    `1  {\fs80\fscx120\fsp1}exam{\fs95\t(\fscx150)}ple`  
    -> After running (assuming default scale_y=100) ->   
    `1  {\fscy1000\fs8\fscx1200\fsp0.100}exam{\fscx1266\fscy1055\fs9\t(\fscx1583)}ple`  
* Warning  
    不允许 `\t(fs)` 代码  

## 2. C Gradient
* Feature  
    对逐行/逐帧字幕，自动填写中间行标签代码，以渐变模式填充  

    对Mocha无法正常追踪的片段，进行手动调整   
    便捷实现反复变色/闪烁效果的标签填充  
    便捷实现彩虹边框/阴影效果  
    More...
* Usage   
    选中多行字幕 运行LUA脚本    
    设置 setting,mode,rule,accel 选项     
    根据需求在下拉框中选中所需标签，并勾选相应勾选框   
    若标签被 `\t` 包裹，且需要程序生成 `\t` 起止时间等信息，请勾选 `\t` 勾选框(暂不可用)
* GUI
    + setting:   
    时间模式和行模式切换，勾选为时间模式，为渐变插值依据。如为相同时间轴字幕实现空间渐变效果，必须选择行模式；如为逐帧字幕实现空间渐变效果，建议选择时间模式。  
    + accel (float number) arg: (0,+inf):   
    加速度，参数范围 `(0,+∞)` ,当 `accel=1` 时为线性渐变，当 `accel>1` 时为先慢后快的渐变，当 `accel<1` 时为先快后慢的渐变，具体数学形式同 `y=x^a` 在定义域 `(0,1)` 中行为，accel为其中指数因子a。  
    + mode (exact match/custom):  
    exact match: 精确匹配模式，选中标签必须在选中字幕的每一行都出现，且位于相同位置(position)(后面会说明)  
    custom：定制模式，选中标签仅需出现在选中字幕的首位行，但仍需处于相同位置(position)  
    + rule (string):  
    mode 的规则，书写规则为 `%d%d[ht]?,%d%d[ht]?...` 两个数字和一个字母为一个规则块，以半角逗号分隔  
    每个规则块中首位数字为 tag block number, 第二位数字为 tag position number, 第三位字母为 head or tail, 可略去不写。  
    tag block number:   
    `{ tag block 1 } text block 1 { tag block 2 } text block 2 ...`  
    若干一个 text block 前有多个`{}`脚本将自动将其合并  
    行首若缺少 tag block 脚本将自动添加      
    tag position number:  
    你欲操作标签在一个 tag block 中所有该标签中的序数  
    `{\fs1(#1)\bord1\t(\shad1\fs2(#2))\fs9(#3)}` assuming the tag you want to manipulate is `\fs`  
    head or tail:  
    仅对 custom mode 有效，'h'=head，即添加标签至 tag block 首，'t'=tail，即添加标签至 tag block 尾，若略去不写，默认为 'h'。  
    + \t  
    待开发
* Example  
    `1 {\c&H0000FF&}example`  
    `2 example`   
    `3 {\c&H00FF00&}example`  
    -> After running (`custom, rule: 11t, accel=1`)  
    `1 {\c&H0000FF&}example`  
    `2 {\c&H008080&}example`   
    `3 {\c&H00FF00&}example`  
* Warning  
    一次只能运行对一种 tag 进行操作  
    
## 3. C Translation
* Feature  
    Translation: 对逐行/逐帧字幕中的特定标签进行平移(即放大/缩小标签数值)  
    Smooth: 对逐行/逐帧字幕，保持首末行标签大小及大小变化导数不变，改变中间行特定标签大小，形成单峰( single peak )状偏移。

    对存在整体偏移的Mocha生成行，进行细微调整  
    对字幕进行整体平移，如向下平移一个黑边距离  
    > Tip: 勾选 `posy` 和 `clipy` 标签，将对应 `start` 和 `end` 都设为一个黑边距离，其他参数保持默认即可。

    制作3D特效，整体向右平移960pixel   
    More...
* Usage  
    选中多行字幕 运行LUA脚本    
    设置 setting 选项     
    根据需求勾选特效标签勾选框，而后设置对应 start, end, accel, index 等数值  
    > 一次可以勾选多个特效标签 这一点与 C Gradient 不同
* GUI  
    + setting:  
    同 `C Font Resize / GUI / setting`  
    + start (float number): [Translation]  
    选中行首行选中标签将增大数值
    + end (float number): [Translation]  
    选中行末行选中标签将增大数值  
    + deviation (float number): [Smooth]  
    选中行选中标签最大偏移数值   
    + accel (float number) arg: (0,+inf): [Translation/Smooth]  
    Translation: 同 `C Font Resize / GUI / accel`  
    Smooth: 该参数描述 peak 的宽度，accel 越大，peak 越尖 (sharp)  
    + transverse (float number) arg: (0,+inf): [Smooth]  
    该参数描述 peak 的横向偏移，即标签最大偏移行偏移选中行中心的距离，peak 随 transverse 的增大向右移动，当 `transverse=1` 时，横向偏移为零。  
    + index (int number) arg: Z+: [Translation/Smooth]  
    你欲操作标签在该行所有 tag block 中所有该标签中的序数  
    `{\fs1(#1)\bord1\t(\shad1\fs2(#2))} text block 1 {\fs9(#3)} text block 2` assuming the tag you want to manipulate is `\fs`   
    > 对 Smooth 运行的原理，编写了一个可视化可交互的程序：`./information/function smooth.cdf` 可使用 `Mathematica` 打开，以更好地了解各参数的功能。
* Example  
    `1 {\pos(500,500)}example`  
    `2 {\pos(500,500)}example`  
    `3 {\pos(500,500)}example`  
    -> After running (`posx: check, start: 100, end: 200, accel=1`)  
    `1 {\pos(600.000,500)}example`  
    `2 {\pos(650.000,500)}example`   
    `3 {\pos(700.000,500)}example`  
* Warning  
    不支持 `\t(\clip)` 标签  