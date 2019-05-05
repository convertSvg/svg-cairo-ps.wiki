# PostScript

PostScript 是一种编程语言，最适用于列印图像和文字（无论是在纸、胶片或非物质的 `CRT` 都可）。用现今的行话讲，它是页面描述语言。它既可以像程序代码一样具有可读性，又能表示出可任意放大和缩小的矢量图。

Postscript 语言以空格，换行符或水平制表符作为基本分割符，以百分号("%")为注释开始的标志，每行注释在遇到换行符结束，所有的字符都用 `ansi` 编码。

# Encapsulated PostScript

Encapsulated PostScript 是一种被[封装](https://baike.baidu.com/item/封装/2796965)的 PostScript 格式，简称 EPS。它主要包含以下几个特征:

（1）EPS 文件格式又被称为带有预视图象的 PS 格式，它是由一个 PostScript 语言的文本文件和一个（可选）低分辨率的由 `PICT` 或` TIFF` 格式描述的代表像组成。

（2）EPS 文件格式的“[封装](https://baike.baidu.com/item/封装)”单位是一个页面，也就是一个。EPS 文件只包含一个页面的描述。这样，如果有50个页面的出版物就会产生50个 EPS 文件。另外要注意：页面大小可以随着所保存的页面上的物体的整体长方形边界来决定，所以它既可用来保存组版软件中一个标准的页面大小，也可用来保存一个独立大小的对象的矩形区域。

（3）其文本部分同样既可由 `ASCII` 字符写出（这样生成的文件较大，但可直接在普通编辑器中修改和检查），也可以由二进制数字写出（生成的文件小，处理快，但不便修改和检查）。

（4）EPS 文件虽然采用矢量描述的方法，但亦可容纳[点阵图像](https://baike.baidu.com/item/点阵图像)，只是它并非将点阵图像转换为矢量描述，而是将所有像素数据整体以象素文件的描述方式保存。而对于针对象素图像的组版剪裁和输出控制参数，如轮廓曲线的参数，加网参数和网点形状，图象和色块的颜色设备特征文件（Profile）等，都用 PostScript 语言方式另行保存。

# PostScript 与 Encapsulated PostScript 区别

PostScript 语言能够用来描述图形和文本。它既可在传统的 PostScript(PS) 文件中来描述多页的文档，也用于 Encapsulated PostScript(EPS) 文件中来描述插入文档的图形。 PS 和 EPS 主要的区别在于：

- EPS 文件仅仅使用部分特定的 PostScript 操作符。
- EPS 文件必须含有一个 `BoundingBox` 行来确定 EPS 图形的大小。

# Encapsulated PostScript 禁止使用的  PostScript  操作符

由于 EPS 图形需要和其它对象一起共享页面，所以 EPS 文件中不能使用像 选择页面大小 (`a4` 或 `letter`) 和清除整个页 面 (`erasepage`) 等命令。下面是一些不能在 EPS 文件中使用的 PostScript 操作符：

| a3           | a4             | a5            | banddevice    |
| ------------ | -------------- | ------------- | ------------- |
| clear        | cleardictstack | copypage      | erasepage     |
| exitserver   | framedevice    | grestoreall   | initclip      |
| initgraphics | initmatrix     | letter        | legal         |
| note         | prenderbands   | quit          | renderbands   |
| setdevice    | setglobal      | setpagedevice | setpageparams |
| setsccbatch  | setshared      | startjob      | stop          |

尽管下列 PostScript 操作符可以在 EPS 文件中使用，但是不适当的使用它们极易导致错误：

| nulldevice | setcolortransfer | setgstate   | sethalftone   |
| ---------- | ---------------- | ----------- | ------------- |
| setmatrix  | setscreen        | settransfer | undefinedfont |

上面的一些操作符可能会使 PS 到 EPS 的转换失败，另一些则可能导致像 图形位置错误或图形消失等奇怪的问题。因为这些操作符绝大部分不会影响 到 PostScript 的堆栈，所以，在大多数情况下，简单的将这些招致问题的操作符 删除就可解决问题。其它的情形则需要更为复杂的 PostScript 的知识。

# The EPS BoundingBox

习惯上，PostScript 文件的第一行是标明该文件的类型，接下来的几行是 被称为 *header* 或 *preamble* 的注释行 （ PostScript 的注释符也是 %）。 这些注释中的一行就定义了 BoundingBox 。BoundingBox 这行有四个整数值， 分别代表:

1. BoundingBox 的左下角的 **x** 坐标。
2. BoundingBox 的左下角的 ***y*** 坐标。
3. BoundingBox 的右上角的 ***x*** 坐标。
4. BoundingBox 的右上角的 ***y*** 坐标。

```js
%!PS-Adobe-2.0 EPSF-2.0 
%%Creator: gnuplot 
%%DocumentFonts: Times-Roman 
%%BoundingBox: 50 50 410 302 
%%EndComments
```

上面的例子是一个EPS 文件的前五行， 这个 EPS 图形的左下角的坐标是 (50,50)， 右上角的坐标是 (410,302)。这里坐标的单位是 PostScript point， 等于 1/72 英寸。这样上面的这幅图的自然宽度为 5 英寸， 相应的自然高度为 3.5 英寸。需要注意的是 PostScript point 要比  TEX point （等于 1/72.27 英寸）稍大， 在 TEX 和 LATEX 中，PostScript points 被称为 ``big points'' 或简称  `bp`， TEX point 被称为 ``points'' 或简称 `pt`。

# 将  PS  转换为  EPS

单页的 PostScript 文件，如果没有包含不适当的命令的话，可用下述方法转为  EPS 文件并加上 BoundingBox。 由于这些方法 都不检查非法的 PostScript 操作符，所以只有在被转换的 PostScript 文件本身 不含有那些被禁制使用的操作符的情况下，才能得到正确的 EPS 文件。

1. 最方便的是用 GhostScript 里带的 `ps2epsi` 。它可以读入 PostScript 文件并计算 BoundingBox 的参数，然后生成一个含有 PostScript 图形 的 EPS 文件。 最终得到的 EPS 文件是 EPSI 格式，即它在文件的开始部分带有一个底分辨率的预览位图。因为这个预览位图是 ASCII编码 的，使得文件变大。
2. 另一种方法是计算 BoundingBox 的参数，然后把它加到 PostScript 文件中 或作为插图命令的参数（比如用 `\includegraphics` 的  `bb` 方式）。计算 BoundingBox 的方法有以下几种:

- 用 Ghostview 或 GSview 将 PostScript 图形打开，当鼠标在图形上移动时就会显示相应的坐标（以页面的左下角为参照点）。 记下图形的左下角和右上角的坐标就可确定它的 BoundingBox。

- 将 PostScript 图形打印一份，测量它的左下角和右上角到页面的左下角 的水平和垂直距离（以英寸为单位），然后乘以 ![$72$](http://www.ctex.org/documents/latex/graphics/img14.gif) 就可得到 它的 BoundingBox。

- 使用 `bbfig`。`bbfig` 是一个脚本文件， 它在 PostScript 图形文件前面加入一些 PostScript 命令并送往  PostScript 打印机。这时加入的命令会计算 BoundingBox， 然后将结果打印在 PostScript 图形上面。

## 应用和学习

Post Script 非常适合制作学术论文插图，因为在很多顶尖学术期刊要求示意图必须为矢量图，而 Latex 支持的矢量图一般都是 eps 格式的矢量图。[Adobe](https://baike.baidu.com/item/Adobe)公司的[illustrator](https://baike.baidu.com/item/illustrator)和免费软件[Inkscape](https://baike.baidu.com/item/Inkscape)都支持eps格式矢量图的编辑。公式编辑器[MathType](https://baike.baidu.com/item/MathType)，几何作图软件[Geogebra](https://baike.baidu.com/item/Geogebra)，还有强大的科学计算软件[Matlab](https://baike.baidu.com/item/Matlab)都支持保存为eps格式矢量图。因此，如果学会了Post Script语言，可以在它们输出的矢量图的基础上加以修改，从而得到更适应论文的插图，对于写出高质量的学术论文有重要意义。

学习PostScript语言推荐的书为Adobe公司发布的Post Script Language Reference Third Edition，这本书可以在公司官网免费下载电子版 。

参考资料：

[PostScript](https://baike.baidu.com/item/PostScript/2192822?fr=aladdin)

[Encapsulated PostScript]([https://baike.baidu.com/item/Encapsulated%20PostScript](https://baike.baidu.com/item/Encapsulated PostScript))

