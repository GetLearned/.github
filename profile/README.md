# 川农信工院复习资料导航

本组织整理四川农业大学信息工程学院各专业、各学期期末复习资料（课件、笔记、实验与习题），按学期拆分仓库维护，方便按需查找与下载。

# 计算机科学与技术

| 学期 | 仓库 | 包含课程（点击直达目录） |
| :--- | :--- | :--- |
| **大二下** | [04-sicau-Sophomore-spring-exam](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam) | [01-数字图像处理](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/01-数字图像处理)、[02-数字逻辑](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/02-数字逻辑)、[03-概率论](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/03-概率论)、[04-毛概](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/04-毛概)、[05-汇编语言程序设计](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/05-汇编语言程序设计)、[06-计算机导论](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/06-计算机导论)、[07-面向对象程序设计C++](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/07-面向对象程序设计C%2B%2B)、[08-面向对象程序设计Java](https://github.com/GetLearned/04-sicau-Sophomore-spring-exam/tree/main/08-面向对象程序设计Java) |
| **大三上** | [05-sicau-junior-fall-exam](https://github.com/GetLearned/05-sicau-junior-fall-exam) | [01-并行分布式计算](https://github.com/GetLearned/05-sicau-junior-fall-exam/tree/main/01-并行分布式计算)、[02-数据库原理技术](https://github.com/GetLearned/05-sicau-junior-fall-exam/tree/main/02-数据库原理技术)、[03-算法分析设计](https://github.com/GetLearned/05-sicau-junior-fall-exam/tree/main/03-算法分析设计)、[04-计算机图形学](https://github.com/GetLearned/05-sicau-junior-fall-exam/tree/main/04-计算机图形学)、[05-计算机组成原理](https://github.com/GetLearned/05-sicau-junior-fall-exam/tree/main/05-计算机组成原理) |
| **大三下** | [06-sicau-junior-spring-exam](https://github.com/GetLearned/06-sicau-junior-spring-exam) | [01-习思](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/01-习思)、[02-软件工程](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/02-软件工程)、[03-操作系统](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/03-操作系统)、[04-人工智能导论](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/04-人工智能导论)、[05-信息安全技术](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/05-信息安全技术)、[06-高数2](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/06-高数2)、[07-微机原理与接口技术](https://github.com/GetLearned/06-sicau-junior-spring-exam/tree/main/07-微机原理与接口技术) |
| **大四上** | [07-sicau-senior-fall-exam](https://github.com/GetLearned/07-sicau-senior-fall-exam) | [01-编译原理](https://github.com/GetLearned/07-sicau-senior-fall-exam/tree/main/01-编译原理)、[02-机器学习](https://github.com/GetLearned/07-sicau-senior-fall-exam/tree/main/02-机器学习)（持续更新） |

# 数据科学与大数据

> 待完善，欢迎同学补充资料或提交 PR。

# 物联网工程

> 待完善，欢迎同学补充资料或提交 PR。

- [only-for-IoT-Engineering](https://github.com/GetLearned/only-for-IoT-Engineering)：物联网工程相关资料（持续补充中）

# 如何按需下载

单个学期仓库体积较大，直接整库 `git clone` 可能较慢或报错，推荐以下方式按需获取：

1. **单文件下载**：在对应仓库页面点开文件直接下载。
2. **浏览器插件按目录下载**：使用 [GitZip for github](https://microsoftedge.microsoft.com/addons/detail/gitzip-for-github/nlgkiabjnbdndgblhcaobimbpifcdkjj) 勾选单个课程文件夹打包下载。
3. **Git 稀疏克隆（推荐，仅拉取单门课）**：以大三下 `03-操作系统` 为例：

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/GetLearned/06-sicau-junior-spring-exam.git
cd 06-sicau-junior-spring-exam
git sparse-checkout set "03-操作系统"
```

把仓库地址和 `set` 后的目录名替换为需要的学期和课程即可；追加更多课程目录可使用 `git sparse-checkout add "另一个目录"`。

---

希望这些资料能够帮助到你，欢迎补充整理或提交 PR。
