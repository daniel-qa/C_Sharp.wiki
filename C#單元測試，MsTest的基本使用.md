# C#單元测试，MsTest的基本使用

[#](https://blog.csdn.net/magicchz/article/details/125880750)

* **1.前言**

**单元测试**，顾名思义就是针对某个单元的测试，一般情况下是**指最小单元**。

但是这个最小单元也是有区别的，因为单元测试应用在很多方面，比如电视机组装，他的最小单元就是一个电容元件，在C语言中指一个函数，在Java里指一个类，桌面软件中可以指一个窗口等。就是**针对C#语言，而他的的最小单元，是一个函数（属性也可以是最小单元）**。

* **2.MsTest测试原理**

C#语言的方法怎么测试。大部分情况，我们的测试方法就是打断点，然后进入调试，这个方法要求的条件多，过程麻烦，费时间，而且这个叫调试而不是测试。
**白盒测试的方法就是另起一个方法去测试已有的方法，白盒测试的这个性质，注定了是由开发人员来实现白盒测试**。
目前比较常用的单元测试框架，有 **Nunit、vs内置的MSTest以及Xunit，大同小异，本文主要介绍MSTest测试框架**。


* **3.实例操作**

我们创建一个控制台项目

![](https://github.com/daniel-qa/C_Sharp/blob/main/PIC/MstTest.png?raw=true)

我们以一个公司制造电池为例进行单元测试的说明。
**首先，命名一个A公司的类 ACompany**，及其**制造电池的方法MakeBattery(string V, string shape,string type)**，如下

![](https://github.com/daniel-qa/C_Sharp/blob/main/PIC/ACompany.png?raw=true)

前言已经介绍单元测试的概念，是针对方法进行测试的，这也是我们创建一个方法进行测试的原因；

此时，**我们在方法内，右键点击，然后选择创建单元测试**

![](https://github.com/daniel-qa/C_Sharp/blob/main/PIC/%E5%89%B5%E5%BB%BA%E5%96%AE%E4%BD%8D%E6%B8%AC%E8%A9%A6.png?raw=true)