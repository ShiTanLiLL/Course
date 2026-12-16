# CS 核心名课实验工作区（WSL · 方案 A 总仓库）

统一存放 7 门国外 CS 顶级公开课的实验代码与说明；结构化知识笔记、分层提示与复盘沉淀在 Obsidian（`1 专精知识/计算机基础学习-gemini-neon/`）。

## 7 门课程通关序列与环境策略

| 序位 | 目录 | 课程 | 环境策略 | 状态 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `01-cmu-15-213/` | CMU 15-213 (CSAPP) | WSL Ubuntu 20.04 原生（`gcc`/`gdb`/`gcc-multilib`/`valgrind`） | 🔄 进行中 |
| 2 | `02-mit-6.s081/` | MIT 6.S081 (xv6) | RISC-V 工具链 + QEMU | ⚪ 待解锁 |
| 3 | `03-mit-6.5840/` | MIT 6.5840 (原 6.824) | Go | ⚪ 待解锁 |
| 4 | `04-mit-6.102/` | MIT 6.102 (原 6.031) | TypeScript / Node | ⚪ 待解锁 |
| 5 | `05-cmu-15-445/` | CMU 15-445 (BusTub) | Docker 隔离（C++20 / Clang） | ⚪ 待解锁 |
| 6 | `06-stanford-cs144/` | Stanford CS144 | 现代 C++ / CMake（可 Docker 隔离） | ⚪ 待解锁 |
| 7 | `07-crafting-interpreters/` | Crafting Interpreters | Java / C | ⚪ 待解锁 |

## 目录规范
每门课内部统一采用三层结构：
- `downloads/`：原始官方压缩包存档（已加入 `.gitignore`，仅本地保留，方便随时重置实验）
- `docs/`：官方实验手册 PDF（Writeup）
- `labs/`：实际动手编码的实验源码区
