# Algorithm1024 - 算法题解仓库

## 项目简介

这是一个算法学习和练习的代码仓库，主要包含：
- **LeetCode 题解**：450+ 道 LeetCode 算法题的 Java 实现
- **《程序员代码面试指南》**：经典算法面试题目的代码实现

## 项目结构

```
algorithm1024/
├── src/
│   └── main/
│       └── java/
│           └── cn/
│               └── iocoder/
│                   └── algorithm/
│                       ├── leetcode/          # LeetCode 题解
│                       │   ├── common/        # 公共数据结构（ListNode, TreeNode 等）
│                       │   ├── no0001/        # 两数之和
│                       │   ├── no0002/        # 两数相加
│                       │   ├── no0003/        # 无重复字符的最长子串
│                       │   └── ...
│                       └── daimamianshizhinan/ # 程序员代码面试指南
│                           └── p317/
├── lab-09/                  # Spring Boot 实验模块（待删除）
├── pom.xml
└── README.md
```

## 技术栈

- **语言**：Java
- **构建工具**：Maven
- **项目管理**：多模块 Maven 项目

## LeetCode 题解说明

LeetCode 题解按照题号进行组织，每个题目都在独立的包中：
- 包名格式：`no0001`、`no0002` 等（题号补齐为 4 位数字）
- 每个题目包含一个或多个解法
- 部分题目提供了多种解题思路和优化方案

### 常用数据结构

在 `leetcode/common/` 目录下提供了常用的数据结构定义：
- `ListNode`：链表节点
- `TreeNode`：二叉树节点
- 其他辅助类

## 使用方法

### 克隆项目

```bash
git clone <repository-url>
cd algorithm1024
```

### 编译项目

```bash
mvn clean compile
```

### 运行测试

```bash
mvn test
```

## 学习建议

1. **循序渐进**：从简单题目开始，逐步提升难度
2. **多种解法**：同一题目尝试多种解题思路
3. **时间空间复杂度**：关注算法的时间和空间复杂度优化
4. **代码规范**：保持良好的代码风格和注释习惯

## 贡献指南

欢迎提交 Pull Request 来完善题解或添加新的题目解答。

### 代码规范

- 使用清晰的变量命名
- 添加必要的注释说明算法思路
- 注明时间和空间复杂度

## License

本项目仅供学习交流使用。

## 联系方式

如有问题或建议，欢迎提交 Issue。

---

⭐ 如果这个项目对你有帮助，欢迎 Star！
