# Java_Work

> 基于 Java Swing 与 MySQL 的学生选课与成绩管理系统。

[![Java](https://img.shields.io/badge/Java-Swing-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JDBC](https://img.shields.io/badge/JDBC-MySQL_Connector-4479A1?style=flat-square)](https://dev.mysql.com/doc/connector-j/en/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/Java_Work?style=flat-square&logo=github)](https://github.com/Rson9/Java_Work/commits/main)
[![Stars](https://img.shields.io/github/stars/Rson9/Java_Work?style=flat-square&logo=github)](https://github.com/Rson9/Java_Work/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/Java_Work?style=flat-square&logo=github)](https://github.com/Rson9/Java_Work/forks)

**简体中文** | [English](README.md)

## 概述

一个桌面端教学管理系统，区分学生和教师两种角色，通过 Swing 图形界面完成注册登录、修改密码、课程管理、选课和成绩管理，数据持久化到 MySQL。

## 功能特性

- **双角色登录**：学生使用学号、教师使用工号登录，支持新用户注册。
- **密码修改**：学生和教师均可修改自己的登录密码。
- **课程管理**：教师可新增、修改、删除课程，查看选课情况。
- **学生选课**：学生可选课、退课，并受课程容量限制。
- **成绩管理**：教师录入和修改成绩，学生查询个人成绩。
- **账号校验**：注册时检查账号是否已存在。

## 技术栈

- Java（Swing / AWT 桌面界面）
- JDBC + MySQL Connector/J 8.0.31
- MySQL 8

## 环境要求

- JDK 8 或更高版本
- MySQL 8
- IntelliJ IDEA（推荐）或命令行 `javac` / `java`

## 快速开始

### 1. 初始化数据库

在 MySQL 中创建数据库 `bigg`：

```sql
CREATE DATABASE bigg DEFAULT CHARACTER SET utf8mb4;
USE bigg;
```

根据代码中的查询字段创建所需数据表：

| 表名 | 主要字段 |
| --- | --- |
| `studentab` | `ID`、`Name`、`Major`、`password` |
| `teachertab` | `id`、`name`、`password` |
| `coursetab` | `no`、`Name`、`Score`、`Allowance`、`teacherid` |
| `gradetab` | `no`、`student`、`course`、`grade` |

随后导入示例数据：

```bash
mysql -u root -p bigg < sql_data/studentab.sql
mysql -u root -p bigg < sql_data/teachertab.sql
mysql -u root -p bigg < sql_data/coursetab.sql
mysql -u root -p bigg < sql_data/gradetab.sql
```

示例账号（密码均为 `123456Aa`）：

| 角色 | 账号 |
| --- | --- |
| 学生 | `2204020401`（张三） |
| 教师 | `2201010101`（张一） |

> [!WARNING]
> `sql_data/` 中只有示例数据的 `INSERT` 语句，不包含建表语句，需要先按上表字段建立数据表。

### 2. 修改数据库连接

数据库连接硬编码在 `src/dao/Dao.java`：

```java
String dbURL = "jdbc:mysql://localhost:3306/bigg";
String userName = "root";
String userPwd = "123456";
```

请按本机 MySQL 配置修改用户名和密码。

### 3. 运行项目

使用 IntelliJ IDEA 打开项目根目录，确认 `lib/mysql-connector-j-8.0.31.jar` 已加入模块依赖，然后运行 `src/main/Main.java`。

或使用命令行编译运行：

```bash
javac -encoding UTF-8 -cp lib/mysql-connector-j-8.0.31.jar -d out $(find src -name '*.java')
java -cp out:lib/mysql-connector-j-8.0.31.jar main.Main
```

Windows 下 classpath 分隔符改为 `;`。

## 使用说明

程序启动后进入主菜单：

1. 选择「学生登录 / 学生注册」或「教师登录 / 教师注册」。
2. 学生登录后可以修改密码、进入选课管理、查询成绩。
3. 教师登录后可以修改密码、管理课程信息、管理成绩信息。

## 项目结构

```text
src/
  main/        程序入口、登录注册、主菜单界面
  user/        学生、教师用户模型
  course/      课程模型与课程管理界面
  grade/       成绩模型与成绩管理界面
  dao/         JDBC 数据访问与账号校验
sql_data/      学生、教师、课程、成绩示例数据
lib/           MySQL JDBC 驱动
out/           编译输出目录
```

## 说明

> [!NOTE]
> 项目为课程作业性质，数据库连接信息和演示密码直接写在源码中，仅适合本地学习使用。`out/` 目录为 IDE 编译产物，无需手动维护。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
