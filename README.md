# dsh-pet-index

DSH（DeepSeek Harness）插件索引 + 静态 npm 源，供「插件市场 → 发现」使用。

## 怎么用

1. 在 DSH 里打开 **插件 → 实验性插件 → 自定义插件索引**
2. 切到 **发现** 标签 → **添加索引源**
3. 粘贴本仓库的索引地址：

   ```
   https://kakjgj2.github.io/dsh-pet-index/index.json
   ```

4. 搜索「桌宠小助手」或 `dsh-desktop-mascot` → 点 **安装**

## 收录的插件

| 插件 | 说明 |
|---|---|
| `dsh-desktop-mascot` | 桌宠小助手 —— 始终置顶的像素小人，每轮结束用角色音提醒并报花费。仅 Windows。 |

## 包从哪里来

本仓库同时充当一个**静态 npm 源**：`npm/` 下放着安装包 tgz 与它的版本元数据，
索引里的 `source.registry` 指向 `https://kakjgj2.github.io/dsh-pet-index/npm/`。
DSH 安装时直接从本仓库（GitHub Pages）下载，不经过 npmjs.com。

## 结构

- `index.json` — DSH 插件索引（format: 1）
- `icons/pet.png` — 插件图标
- `npm/dsh-desktop-mascot` — 版本元数据（npm registry 文档格式）
- `npm/tarballs/dsh-desktop-mascot-0.1.0.tgz` — 安装包

索引格式遵循 DSH 官方规范（`format: 1`）。
