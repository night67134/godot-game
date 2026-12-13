# godot-game

一个基于 **Godot 4** 的练习项目，用来熟悉 Godot 编辑器、GDScript 脚本以及 Git / GitHub 工作流。

## 环境要求

| 项目 | 版本 / 说明 |
| --- | --- |
| 引擎 | Godot **4.7**（Forward+ 渲染器） |
| 脚本语言 | GDScript |
| 3D 物理 | Jolt Physics |
| 平台 | Windows（D3D12 渲染驱动） |

## 运行项目

```bash
git clone https://github.com/night67134/godot-game.git
```

1. 安装 Godot 4.7
2. 用 Godot 打开项目根目录下的 `project.godot`
3. 按 <kbd>F5</kbd> 运行（主场景 `conding.tscn`）

## 项目结构

| 路径 | 说明 |
| --- | --- |
| `project.godot` | 项目配置文件 |
| `conding.tscn` | 主场景，根节点为 `Node2D`，内含一个 `Sprite2D` |
| `coding_1.gd` | 主场景中 `Sprite2D` 的脚本 |
| `icon.svg` | 项目图标 |

## 关于版本控制

`.godot/` 目录存放引擎的导入缓存与临时数据，已通过 `.gitignore` 排除在仓库之外。

克隆项目后首次用 Godot 打开时，引擎会自动重建该目录，因此第一次打开会稍慢，这是正常现象。

## 开发进度

- [x] 创建 Godot 工程
- [x] 搭建主场景（Node2D + Sprite2D + 图标）
- [ ] 编写角色控制脚本
- [ ] 制作第一个关卡
- [ ] 导出 Windows 可执行文件

## 许可证

本项目暂未添加许可证。