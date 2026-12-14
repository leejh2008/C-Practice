<div align="center">
  <img src="assets/banner.svg" alt="C Practice" width="100%">
</div>

<div align="center">

![C](https://img.shields.io/badge/C-C99-2dd4bf?style=flat-square&logo=c&logoColor=white)
![DevCpp](https://img.shields.io/badge/IDE-Dev--C%2B%2B-5eead4?style=flat-square)
![Luogu](https://img.shields.io/badge/洛谷-6_题-14b8a6?style=flat-square)
![Lanqiao](https://img.shields.io/badge/蓝桥杯-5_题-0d9488?style=flat-square)
![last commit](https://img.shields.io/github/last-commit/leejh2008/C-Practice?style=flat-square&color=2dd4bf)

</div>

C 语言的入门到数据结构。从 `scanf` / `printf` 开始，到用 `malloc` 手写动态数组，再到把链表从零建起来、正着走一遍倒着走一遍。

**全部带中文注释**，包括当时踩的坑。和 [`Java-study-routine`](https://github.com/leejh2008/Java-study-routine) 是并行的两条线，同一批题目会换语言再写一遍，对比两种语言的差别。

<br>

## 📊 一眼看过去

<table>
  <tr>
    <td align="center" width="25%">
      <h2>26</h2>
      <sub>C 源文件</sub>
    </td>
    <td align="center" width="25%">
      <h2>1933</h2>
      <sub>代码行数</sub>
    </td>
    <td align="center" width="25%">
      <h2>11</h2>
      <sub>算法题解</sub>
    </td>
    <td align="center" width="25%">
      <h2>6</h2>
      <sub>数据结构练习</sub>
    </td>
  </tr>
</table>

<br>

## 📁 目录结构

```text
C-Practice/
├── 01-basics/          基础语法 · 6 个
├── 02-luogu/           洛谷题解 · 6 个
├── 03-lanqiao/         蓝桥题解 · 5 个
├── 04-algorithm/       算法与数学 · 3 个
├── 05-data-structure/  数据结构 · 6 个
└── assets/             仓库头图
```

<br>

## 🗂 内容导航

### 一 · 基础语法

| 文件 | 内容 | 考点 |
| :-- | :-- | :-- |
| [`main1001.cpp`](01-basics/main1001.cpp) | 计算两数之和 | `scanf` / `printf` 格式符 |
| [`main1002.cpp`](01-basics/main1002.cpp) | 洛谷：计算三角形面积 | 浮点运算、`%.2f` |
| [`main1003.cpp`](01-basics/main1003.cpp) | 倒序输出 | 数组反向遍历 |
| [`10121.cpp`](01-basics/10121.cpp) | 用函数算周长 | 函数定义与返回值 |
| [`10131.cpp`](01-basics/10131.cpp) | 闰年展示 | 分支判断、区间遍历 |
| [`10311.cpp`](01-basics/10311.cpp) | 递归求阶乘 | 递归终止条件 |

### 二 · 洛谷题解

| 文件 | 题目 | 考点 |
| :-- | :-- | :-- |
| [`main10032.cpp`](02-luogu/main10032.cpp) | 统计单词数 | 字符串处理、边界情况 |
| [`main10041.cpp`](02-luogu/main10041.cpp) | 笨小猴 | `sqrt` 开平方、质数判断 |
| [`main10042.cpp`](02-luogu/main10042.cpp) | 珠心算测验 | 数组去重、枚举 |
| [`main10263.cpp`](02-luogu/main10263.cpp) | P5740 最厉害的学生 | 结构体排序 |
| [`main10264.cpp`](02-luogu/main10264.cpp) | P5741 旗鼓相当的对手（加强版） | 结构体、多条件比较 |
| [`main10301.cpp`](02-luogu/main10301.cpp) | P5738 歌唱比赛 | 去掉最高最低分求平均 |

### 三 · 蓝桥题解

| 文件 | 题目 | 考点 |
| :-- | :-- | :-- |
| [`10151.cpp`](03-lanqiao/10151.cpp) | 社团出游 | `qsort` + 比较函数 |
| [`10161.cpp`](03-lanqiao/10161.cpp) | 迎新配送 | 输入处理 |
| [`10162.cpp`](03-lanqiao/10162.cpp) | 讲义补订 | 区间计算 |
| [`10171.cpp`](03-lanqiao/10171.cpp) | 社区合影 | 数据量到 1e5，冒泡/选择/插入会超时，得换高效排序 |
| [`10172.cpp`](03-lanqiao/10172.cpp) | 彩带拆除 | 数组上限留余量（略大于 1e5） |

### 四 · 算法与数据结构

| 文件 | 内容 | 用到了什么 |
| :-- | :-- | :-- |
| [`10051.cpp`](04-algorithm/10051.cpp) | 选择排序 | 双层循环、交换 |
| [`main10061.cpp`](04-algorithm/main10061.cpp) · [`main10062.cpp`](04-algorithm/main10062.cpp) | 质数筛 / 质数口袋 | 筛法、质数判定 |
| [`10111.cpp`](05-data-structure/10111.cpp) · [`10201.cpp`](05-data-structure/10201.cpp) | **手写动态数组** | `malloc` / `realloc` / `free`、容量翻倍 |
| [`main10261.cpp`](05-data-structure/main10261.cpp) · [`main10262.cpp`](05-data-structure/main10262.cpp) | 结构体 → 链式结构初步 | `typedef struct`、`->` 访问成员 |
| [`链表11011.cpp`](05-data-structure/链表11011.cpp) | **单链表**：创建、插入、删除、查找、遍历 | 结点结构、指针操作 |
| [`链表11081.cpp`](05-data-structure/链表11081.cpp) | 链表进阶：**原地反转** + 整表释放 | 三指针法反转、防止内存泄漏 |

<br>

## 🔗 链表这条线

两个文件是一条完整的学习路径，建议按顺序看：

<table>
<tr>
<td width="50%" valign="top">

### 1️⃣ 先把链表跑起来
`链表11011.cpp`

头插 / 尾插建表、按值查找、删除结点、遍历打印。
重点在**指针怎么挪**，以及删除时怎么不把链断掉。

</td>
<td width="50%" valign="top">

### 2️⃣ 再让它能倒着走
`链表11081.cpp`

三指针法原地反转（`pre` / `curr` / `next`），
加一个 `release()` 逐个 `free`，避免整表泄漏。

</td>
</tr>
</table>

```c
// 反转的核心就三行，顺序不能错
next = curr->next;   // 先存住后面
curr->next = pre;    // 掉头
pre = curr;          // pre 前进
curr = next;         // curr 前进
```

<br>

## ▶️ 怎么跑

代码在 **Dev-C++** 里写的，`main` 为入口，直接按 F11 编译运行。

命令行也行：

```bash
gcc 01-basics/main1001.cpp -o main1001 && ./main1001
```

> ⚠️ 源文件里有中文注释，用命令行编译时如果报编码错误，加 `-finput-charset=UTF-8`，或者直接在 Dev-C++ 里跑。

<br>

## 📮

- GitHub：[@leejh2008](https://github.com/leejh2008)
- Java 那边的姊妹仓库：[Java-study-routine](https://github.com/leejh2008/Java-study-routine)
- 邮箱：lijinhong2008@outlook.com

<div align="center">
  <sub>指针第一次跑通的那天，印象比想象中深。</sub>
</div>
