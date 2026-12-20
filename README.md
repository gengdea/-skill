[README.md](https://github.com/user-attachments/files/36604591/README.md)
# proto-prd

> 为产品经理的 HTML 原型自动搭建「数字标注 + 左侧需求备注 + 右侧 PRD 文档」三件套联动体系。
>
> 原型上打绿色数字标 → 左栏按「模块 → 流程 → 步骤 → 字段」写需求备注 → 右栏固定显示全项目 PRD（目录 + 正文）。
> 切页不丢、跨页共享；支持在原型上点选字段手动补写/修改/删除备注，并导出单文件 HTML 给开发。

---

## 一、它解决什么

产品经理做 HTML 原型时，通常还要另写一份 PRD，标注和文档两头对不上。本技能把两者绑定：

- 原型元素上的每个数字标（①②③…）都对应左栏一条需求备注，双向点击定位；
- 标注通过 `prdRef`（如 `4.1.7`）关联右侧 PRD 章节，点击跳转；
- 左栏备注**每页独立**，右栏 PRD **全项目唯一**；
- 改需求只需改 `prd/prd.md`，改备注只需改 `prd/annotations.json`，重新构建即可。

## 二、核心模型（三件套）

| 部件 | 载体 | 作用范围 |
|---|---|---|
| 数字标注 | 原型元素右上角绿色圆标 | 单页：编号在当前页从 1 连续 |
| 左侧「需求备注」面板 | 模块 → 流程 → 步骤 → 字段 树 | 单页：每个页面各一份 |
| 右侧「PRD · 需求文档联动」面板 | 目录 + Markdown 正文 | 全项目：切页固定显示同一份 |

联动规则：

1. 先有标注，才可写备注；左侧备注 ↔ 原型数字标双向点击定位。
2. 新开页面 = 独立一份需求备注，页面之间不混排。
3. 右侧 PRD 全局唯一，任何页面同位置同内容。
4. 标注与 PRD 章节通过 `prdRef` 关联，点击跳转。

## 三、目录结构

技能本身：

```
proto-prd/
├── SKILL.md                      # 技能说明与完整工作流（AI 入口）
├── README.md                     # 本文件
├── references/
│   ├── prd-outline.md            # PRD 大纲与每章写法
│   ├── annotation-spec.md        # 标注 JSON 字段全表与选择器写法
│   └── ui-spec.md                # 面板视觉与交互规范
├── scripts/
│   ├── build.py                  # 构建：生成数据 + 注入页面
│   └── check.py                  # 自检：选择器/编号/引用/注入校验
└── assets/
    ├── prd-panel.css             # 面板样式（构建时复制到原型）
    ├── prd-panel.js              # 面板运行时（构建时复制到原型）
    └── prd-data.example.js       # 数据示例
```

应用后的原型目录：

```
<原型目录>/
├── prd/
│   ├── prd.md                    # PRD 全文（唯一真源，可直接改）
│   └── annotations.json          # 各页面的需求备注数据
├── assets/
│   ├── prd-panel.css             # 运行时资源（生成，勿手改）
│   ├── prd-panel.js              # 运行时资源（生成，勿手改）
│   └── prd-data.js               # 运行时资源（由 build 生成，勿手改）
├── index.html
└── ...
```

## 四、环境要求

- Python 3.8+（仅使用标准库，无第三方依赖）
- 产出为纯静态 HTML，双击即可打开，无需启动服务

## 五、快速开始

### 1. 准备需求文档（闸门，不可跳过）

检查 `<原型目录>/prd/prd.md` 是否存在且非空：

- **不存在**：先与用户确认。同意后按 `references/prd-outline.md` 的大纲自动生成 PRD；不同意则只做原型，并在交付时告知右栏暂空。
- **已存在**：直接进入下一步。

### 2. 写标注数据 `prd/annotations.json`

格式见 `references/annotation-spec.md`。最小骨架：

```json
{
  "meta": { "project": "采购询价管理系统", "version": "v1.0", "pm": "PM", "date": "2026-09-21" },
  "pages": [
    {
      "id": "xj-new",
      "file": "xj-new.html",
      "title": "询价新增页",
      "annotations": [
        {
          "no": 1,
          "id": "recq-add-btn",
          "target": "#btn-recq-add",
          "label": "新增推荐按钮",
          "module": "1. 新增推荐按钮",
          "group": "新增流程",
          "title": "点击打开弹窗，表单字段:",
          "prdRef": "4.1.7",
          "items": [
            { "text": "问题内容（必填，最多40字）" },
            { "text": "展示选择", "children": ["PC + 移动端", "仅PC端", "仅移动端"] }
          ],
          "notes": "补充说明（可选）"
        }
      ]
    }
  ]
}
```

`target` 选择器硬规矩：

- 先读页面 HTML，确认元素真实存在再写；
- 优先给元素加 `id` 用 `#id`，否则用稳定类名 / `tag.class` / `[attr=val]`；
- 只支持 `#id`、`.class`、`tag`、`[attr=val]`、后代空格、子代 `>`；
- **不支持**伪类（`:hover`）、伪元素（`::before`）、属性运算符（`[a^=b]`）；
- 同一页 `no` 从 1 连续递增；`id` 全局唯一；
- 编号必须手写，`prdRef` 靠它关联，不要用代码块包住整篇 PRD。

### 3. 构建并注入

```bash
python scripts/build.py --set "<原型目录>"
```

执行三件事（幂等，重复跑安全）：

1. 复制 `assets/prd-panel.css` / `prd-panel.js` 到 `<原型目录>/assets/`；
2. 由 `prd.md` + `annotations.json` 生成 `assets/prd-data.js`；
3. 向每个页面注入 `<link>` / `<script>` / `data-prd-page`。

可选参数：`--annotations <json>`、`--prd <md>`、`--no-inject`。

### 4. 自检（不可跳过）

```bash
python scripts/check.py --set "<原型目录>"
```

检查项：

1. 标注编号在本页内唯一且连续（1..N）；
2. 标注 `id` 全局唯一；
3. `target` 选择器能在对应页面 HTML 中命中元素；
4. `prdRef` 能在 PRD 标题中找到；
5. 页面文件存在且 `body` 已声明 `data-prd-page`；
6. 运行时资源与 `prd-data.js` 已就位。

**退出码 0 = 全部通过**；存在错误会返回 1，必须修到全绿再交付。

### 5. 交付

告知用户：

- 直接双击页面 html 即可看联动效果；
- 改 `prd/prd.md` 改 PRD，改 `prd/annotations.json` 改备注，改完重跑 `build.py`；
- 两侧面板可拖拽调宽、可展开/收起，状态记在浏览器 localStorage。

## 六、界面操作

| 部件 | 行为 |
|---|---|
| 数字标 | 绿圆标挂目标元素右上角；hover 出气泡；点击与左栏条目双向联动 |
| 左栏 | 页面 id + 标注数 + 树形备注 + `PRD x.y.z →` 章节 chip |
| 左栏折叠 | 模块/步骤行 `▾/▸` 逐级展开收缩，状态存 localStorage |
| 左侧面板开合 | 头部 `✕` 收起，边缘出现拉手，点击拉回；`Alt+[` 快捷切换 |
| 右侧面板开合 | 头部 `✕` 收起，边缘拉手拉回；`Alt+]` 快捷切换 |
| 布局模式 | 默认「内容避让」：原型推到中间走廊；左栏页脚可切「浮层覆盖」 |
| 面板宽度 | 可拖拽 240~720px，状态存 localStorage |

## 七、PM 手动操作

### 手动添加备注

1. 左栏「需求备注」右上角 `+` → 进入拾取模式（可标注字段出现绿色虚线框）；
2. 点击原型目标字段 → 出现绿色圆标（待确认），底部弹出编辑框；
3. 填「一级标题 / 二级标题 / 字段名称 / 需求备注」（一二级标题下拉可选，支持自定义）；
4. 保存入栏并自动重排编号，或取消作废。

### 修改 / 删除已有备注

| 来源 | 修改 | 删除 |
|---|---|---|
| 手动新增（localStorage） | 直接改 | 直接移除 |
| AI 生成（annotations.json） | 存「用户覆盖」，AI 原文不动 | 存「隐藏标记」，渲染时跳过 |

入口：列表行悬停 `✎`/`🗑`；左栏头部 `✎`（需先选中一条）；编辑弹窗左下角「删除本条」。

### 数据存放与导出

| 事项 | 说明 |
|---|---|
| 存放位置 | `localStorage['prd-user-annotations']`，按页面 id 分组，刷新不丢 |
| 导出单文件 HTML | 左栏页脚；原型 + 全部备注 + PRD 打包成一个自包含 HTML，直接发开发 |
| 导出备注 JSON | 左栏页脚；导出手动新增 + `overrides` + `hidden`，交回 AI 合并进 `annotations.json` |

> 静态 HTML 无法写回自身文件：实时显示靠 localStorage，交付开发走「导出单文件 HTML」。

## 八、AI 侧合并导出数据

用户交回导出的 JSON 时：

1. `target` 换成稳定选择器：优先给元素补 `id` 再写 `#id`，否则用 `field.path`（含 `:nth-of-type(n)`，校验脚本已支持）；
2. 删掉 `targetAlt` / `field` / `note` 等运行时字段，按 `references/annotation-spec.md` 补齐 `id`、`no`、`prdRef`；
3. `overrides` 写回同 `id` 条目，`hidden` 从 `annotations.json` 删除；
4. 跑 `build.py` + `check.py`。

## 九、红线（违反即返工）

1. 禁止跳过需求文档闸门（没有 `prd/prd.md` 时必须先确认，不能先干完再补问）；
2. 禁止凭想象写 `target`，必须跑 `check.py` 验证；
3. 禁止把多页备注塞进一个页面，每页一个 `pages[]` 条目；
4. 禁止手改 `assets/prd-data.js`（生成物，会被覆盖）；
5. 禁止每个页面各写一份 PRD，PRD 全局唯一；
6. 禁止跳过自检；
7. 新建页面时同步补 `annotations.json` 条目，并在旧页面补通往新页面的标注；
8. 禁止把 `#prd-u-*` 等运行时临时 id 写进 `annotations.json`。

## 十、参考文档

- `SKILL.md` — 完整技能说明与工作流
- `references/prd-outline.md` — PRD 大纲与每章写法
- `references/annotation-spec.md` — 标注字段全表、选择器写法
- `references/ui-spec.md` — 面板视觉与交互规范
- `assets/prd-data.example.js` — 数据示例
