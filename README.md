# ruoyi-vue3-ui

基于 Vue3 的前后端分离后台管理系统前端（[GitHub](https://github.com/wenb1n-dev/ruoyi-vue3-ui)），使用 [Vite](https://cn.vitejs.dev) 构建，UI 界面经过全新设计，与原版若依样式完全不同。

## 技术栈

| 类别 | 技术 |
| :--- | :--- |
| 前端框架 | Vue 3 |
| 构建工具 | Vite |
| UI 组件库 | Element Plus |
| 状态管理 | Pinia |
| 路由 | Vue Router 4 |
| 样式 | SCSS |
| HTTP | Axios |
| 图表 | ECharts |

## 快速开始

```bash
# 安装依赖
npm install --registry=https://registry.npmmirror.com

# 启动开发服务
npm run dev

# 构建测试环境
npm run build:stage

# 构建生产环境
npm run build:prod
```

## 项目结构

```
src
├── api          # 接口请求
├── assets       # 静态资源（样式、图标、图片）
├── components   # 公共组件
├── directive    # 自定义指令
├── layout       # 页面布局框架
├── plugins      # 插件
├── router       # 路由配置
├── store        # 状态管理（Pinia）
├── utils        # 工具函数
└── views        # 页面视图
    ├── monitor  # 系统监控
    ├── system   # 系统管理
    └── tool     # 系统工具
```

## 功能模块

- **系统管理**：用户、部门、岗位、菜单、角色、字典、参数、通知公告
- **系统监控**：在线用户、定时任务、数据监控、服务监控、缓存监控、日志管理
- **系统工具**：代码生成、在线构建器、系统接口、连接池监视

## 配套后端

本项目为前端仓库，需配合后端 [RuoYi-Vue](https://gitee.com/y_project/RuoYi-Vue) 使用。

## 许可证

本项目基于 [MIT License](LICENSE) 开源，衍生自 RuoYi 项目。
