# 今天吃什么 - 美食推荐小程序

一个帮助用户决定用餐选择的小程序原型。

## 功能特点

- 随机推荐美食
- 按分类浏览美食
- 收藏喜欢的美食
- 添加自定义美食
- 个性化设置（忌口、偏好等）

## 项目结构

```
food-recommendation/
├── css/
│   └── style.css          # 全局样式文件
├── images/                # 图片资源目录
├── js/                    # JavaScript 文件目录
├── pages/                 # 页面文件
│   ├── home.html         # 首页（随机推荐）
│   ├── category.html     # 分类页面
│   ├── add.html          # 添加美食页面
│   ├── favorites.html    # 收藏页面
│   └── profile.html      # 个人中心页面
└── index.html            # 主页面（预览所有页面）
```

## 开发说明

本项目使用以下技术：

- HTML5
- CSS3
- JavaScript (原生)
- Font Awesome 图标
- 响应式设计

## 本地开发

1. 克隆仓库：
```bash
git clone [仓库地址]
```

2. 使用Visual Studio Code打开项目文件夹

3. 使用Live Server插件运行项目：
   - 安装Live Server插件
   - 右键index.html，选择"Open with Live Server"

## 贡献指南

1. Fork 本仓库
2. 创建您的特性分支 (git checkout -b feature/AmazingFeature)
3. 提交您的更改 (git commit -m 'Add some AmazingFeature')
4. 推送到分支 (git push origin feature/AmazingFeature)
5. 开启一个 Pull Request

## 待实现功能

- [ ] 后端API集成
- [ ] 用户认证系统
- [ ] 数据持久化
- [ ] 社交分享功能
- [ ] 餐厅位置服务

## 许可证

本项目采用 MIT 许可证