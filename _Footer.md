JVM、JRE、JDK之间的关系
这些是我结合了几个博主的内容

诠释一、

JDK（java development kit）

JDK是Java开发工具包,是整个Java的核心，包括了Java运行环境JRE、Java工具和Java基础类库。

JRE（java runtime environment）

JRE是Java的运行环境，包括JVM标准实现及Java核心类库。

JVM（java virtual machine）

JVM是java虚拟机，是整个java实现跨平台的最核心的部分，能够运行以Java语言写作的软件程序。

三者的关系

JDK=JRE+其他

JRE=JVM+其他


![](https://img2018.cnblogs.com/blog/1451576/201910/1451576-20191009142100654-1716757036.png)
 

JDK安装目录结构解析

![](https://img2018.cnblogs.com/blog/1451576/201910/1451576-20191009142214489-821867190.png)

诠释二、

JVM：

　　JVM即为Java虚拟机，它是Java跨平台实现的最核心的部分，所有的Java程序首先被编译成java.class字节码文件，这种文件可以在JVM上执行，JVM在执行字节码文件时，把其翻译成具体平台上的机器指令执行。（一次编译，到处运行）

JVM执行程序的过程：

　　1.加载.class 文件

　　2.管理并分配内存

　　3.执行垃圾收集

![](https://img2018.cnblogs.com/blog/1451576/201910/1451576-20191009142308500-541257647.png)

JRE：

　　JRE是Java Runtime Environment缩写，指Java运行环境。它包含Java虚拟机（jvm）、Java核心类库和支持文件。它不包含开发工具（JDK）--编译器，调试器和其他工具。

JDK：

　　JDK是（Java Development Kit）的缩写，指的是Java开发工具包。JDK是整个java开发的核心，它包含了JAVA的运行环境（JVM+Java系统类库）和JAVA工具。

三者之间关系：

　　JDK包含JRE，JRE包含JVM。

诠释三、

 　　JDK（Java Development Kit）是针对Java开发员的产品，是整个Java的核心，包括了Java运行环境JRE、Java工具和Java基础类库。Java Runtime Environment（JRE）是运行JAVA程序所必须的环境的集合，包含JVM标准实现及Java核心类库。JVM是Java Virtual Machine（Java虚拟机）的缩写，是整个java实现跨平台的最核心的部分，能够运行以Java语言写作的软件程序。

 　　在计算机开发语言的历史中，从来没有哪种语言像Java那样受到如此众多厂商的支持，有如此多的开发工具。 　　 　　

JDK（Java Development Kit） 　　

　　JDK是Java开发工具包，是Sun Microsystems针对Java开发员的产品。 　　

　　JDK中包含JRE，在JDK的安装目录下有一个名为jre的目录，里面有两个文件夹bin和lib，在这里可以认为bin里的就是jvm，lib中则是jvm工作所需要的类库，而jvm和 lib和起来就称为jre。

　　JDK是整个JAVA的核心，包括了Java运行环境JRE（Java Runtime Envirnment）、一堆Java工具（javac/java/jdb等）和Java基础的类库（即Java API 包括rt.jar）。 　　

　　　　①SE(J2SE)，standard edition，标准版，是我们通常用的一个版本，从JDK 5.0开始，改名为Java SE。 　　

　　　　②EE(J2EE)，enterprise edition，企业版，使用这种JDK开发J2EE应用程序，从JDK 5.0开始，改名为Java EE。 　　

　　　　③ME(J2ME)，micro edition，主要用于移动设备、嵌入式设备上的java应用程序，从JDK 5.0开始，改名为Java ME。 　　 　　 　　　

　　金字塔结构 JDK=JRE+JVM+其它 运行Java程序一般都要求用户的电脑安装JRE环境（Java Runtime Environment）；没有jre，java程序无法运行；而没有java程序，jre就没有用武之地。 　　

Java Runtime Environment（JRE） 　　

　　是运行基于Java语言编写的程序所不可缺少的运行环境。也是通过它，Java的开发者才得以将自己开发的程序发布到用户手中，让用户使用。 　　

　　JRE中包含了Java virtual machine（JVM），runtime class libraries和Java application launcher，这些是运行Java程序的必要组件。 　　

　　与大家熟知的JDK不同，JRE是Java运行环境，并不是一个开发环境，所以没有包含任何开发工具（如编译器和调试器），只是针对于使用Java程序的用户。 　　

JVM（java virtual machine） 　　

　　就是我们常说的java虚拟机，它是整个java实现跨平台的最核心的部分，所有的java程序会首先被编译为.class的类文件，这种类文件可以在虚拟机上执行。 　　

　　也就是说class并不直接与机器的操作系统相对应，而是经过虚拟机间接与操作系统交互，由虚拟机将程序解释给本地系统执行。 　　

　　只有JVM还不能成class的执行，因为在解释class的时候JVM需要调用解释所需要的类库lib，而jre包含lib类库。 　　

　　JVM屏蔽了与具体操作系统平台相关的信息，使得Java程序只需生成在Java虚拟机上运行的目标代码（字节码），就可以在多种平台上不加修改地运行

分类: JAVA基础