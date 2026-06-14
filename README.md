# Oceanpayment UI Design System

Oceanpayment PC 管理后台的 UI 设计规范与组件交互标准，适用于 Vue3 / React / 原生 HTML 项目。

## 仓库结构

```
├── SKILL.md                    # 主规范文档（QoderWork Skill 入口）
├── design-tokens.md            # Design Tokens 完整参考
├── layout-spec.md              # 页面布局规范（含 ASCII 图示）
├── component-interaction.md    # 组件交互行为标准
└── assets/
    ├── tokens.css              # CSS Custom Properties（可直接引入）
    ├── tokens.scss             # SCSS 变量（构建管线可用）
    └── page-layout-*.jpg       # 页面布局参考图
```

## 规范覆盖范围

| 模块 | 内容 |
|------|------|
| Design Tokens | 颜色、间距（4px 栅格）、字体、阴影、z-index、动画 |
| 页面布局 | 列表页、表单页、详情页、仪表盘、错误页 |
| 组件交互 | 六态系统、表单校验、表格操作、弹窗、Toast |
| 图标系统 | 内联 SVG、线性风格、stroke-width 1.5、currentColor |
| 国际化 | `data-i18n` 属性方案、CN/EN 双语 |
| 主题覆写 | Ant Design Vue、Element Plus、Naive UI |

## 作为 QoderWork Skill 使用

1. 将本仓库的 `.skill` 文件拖入 QoderWork 即可安装
2. 安装后，编写 Oceanpayment 前端代码时会自动激活规范约束
3. 也可在对话中直接查询设计规范，如"按钮的 hover 颜色是什么"

## 评分

经完整性评估：**100/100**（所有 P0/P1/P2 问题已修复）

## License

Internal use only - Oceanpayment Team
