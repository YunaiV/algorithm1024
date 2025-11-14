# 算法学习实验室

## 项目简介
- 收录日常算法练习与示例代码，涵盖图、链表、匹配、查找、排序、树等常见主题。
- `lab-09` 模块基于 Maven 管理，使用 `cn.iocoder.springboot.labs.lab09` 包组织多个数据结构与算法的演示类。
- 根目录下的 `src/main/java/cn/iocoder/algorithm` 提供 LeetCode 题解与《代码面试指南》习题代码，可在 IDE 中单独运行。

## 环境要求
- JDK 8 或更高版本
- Maven 3.6+
- 推荐使用 IntelliJ IDEA 或 Eclipse 方便逐个运行带有 `main` 方法的示例

## 快速开始
```bash
# 在仓库根目录执行
mvn -pl lab-09 -am clean compile   # 编译 lab-09 模块
mvn -pl lab-09 -am test            # 运行（若存在）单元测试或示例
```

对于根目录 `src` 下的算法题解，可以直接在 IDE 中运行对应类的 `main` 方法，或使用 `javac/java` 命令行单独编译运行。

## 目录结构
```text
.
├── pom.xml                         # 聚合根工程（artifactId: algorithm1024）
├── src/main/java/cn/iocoder/algorithm
│   ├── leetcode/                   # LeetCode 题解，按题号拆分子目录
│   └── daimamianshizhinan/         # 《代码面试指南》练习代码
└── lab-09/
    ├── pom.xml
    └── src/main/java/cn/iocoder/springboot/labs/lab09
        ├── graph/                  # 图论相关示例
        ├── linkedlist/             # 链表与指针操作
        ├── match/                  # 字符串匹配算法
        ├── search/                 # 查找与搜索策略
        ├── sort/                   # 各类排序实现
        └── tree/                   # 二叉树及相关结构
```

## 模块导航
| 路径 | 说明 |
| --- | --- |
| `lab-09/src/main/java/cn/iocoder/springboot/labs/lab09/graph` | 图的表示、最短路径等示例 |
| `lab-09/src/main/java/cn/iocoder/springboot/labs/lab09/linkedlist` | 常见链表操作与快慢指针技巧 |
| `lab-09/src/main/java/cn/iocoder/springboot/labs/lab09/match` | 字符串匹配（如 KMP、BM 等）的代码骨架 |
| `lab-09/src/main/java/cn/iocoder/springboot/labs/lab09/search` | 二分、回溯等搜索策略 |
| `lab-09/src/main/java/cn/iocoder/springboot/labs/lab09/sort` | 冒泡、快速、归并、计数等排序实现 |
| `lab-09/src/main/java/cn/iocoder/springboot/labs/lab09/tree` | 二叉树、堆与遍历模板 |
| `src/main/java/cn/iocoder/algorithm/leetcode` | LeetCode 题解，通常包含 `Solution` 类与简单演示 |
| `src/main/java/cn/iocoder/algorithm/daimamianshizhinan` | 对应牛客网《代码面试指南》部分题目 |

## 开发建议
- 优先为每段代码补齐 **输入样例与输出说明**，便于快速验证。
- 调整或新增算法时，建议补充注释说明时间/空间复杂度及适用场景。
- 若添加 Maven 新模块，可在根 `pom.xml` 的 `<modules>` 中登记，保持工程结构清晰。

## 参考资料
- [LeetCode](https://leetcode.cn/)
- 《代码面试指南——IT 名企算法与数据结构题目最优解》
- 《数据结构与算法之美》《算法（第4版）》等经典教材
