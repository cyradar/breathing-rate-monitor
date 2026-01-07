# 呼吸频率交互式可视化

夜间呼吸频率监测数据的交互式可视化（22:00-06:00）

## 📊 在线预览

部署后访问：`https://你的用户名.github.io/仓库名/breathing_rate_interactive.html`

## ✨ 功能特性

- 📈 完整的 8 小时呼吸频率曲线（28,800 个数据点）
- 🔍 底部滑块：快速定位到任意时间段
- ⏱️ 时间范围按钮：快速选择 10分钟/30分钟/1小时/2小时
- 🖱️ 鼠标交互：
  - 拖动缩放查看细节
  - 双击重置视图
  - 悬停显示精确数值
- 📱 响应式设计，支持移动端

## 🚀 部署到 GitHub Pages

### 方法一：通过 GitHub 网页端（推荐新手）

1. **创建 GitHub 仓库**
   - 登录 [GitHub](https://github.com)
   - 点击右上角 "+" → "New repository"
   - 仓库名：`breathing-rate-monitor`（可自定义）
   - 设置为 Public
   - 点击 "Create repository"

2. **上传文件**
   - 在仓库页面，点击 "Add file" → "Upload files"
   - 拖入 `breathing_rate_interactive.html` 文件
   - 点击 "Commit changes"

3. **开启 GitHub Pages**
   - 进入仓库的 "Settings" → "Pages"
   - Source 选择：`main` 分支
   - 点击 "Save"
   - 等待 1-2 分钟后，会显示访问链接

4. **获取链接**
   - 链接格式：`https://你的用户名.github.io/breathing-rate-monitor/breathing_rate_interactive.html`
   - 复制该链接，即可在飞书中使用

### 方法二：使用 Git 命令行（推荐熟悉 Git 的用户）

```bash
# 初始化仓库
git init
git add breathing_rate_interactive.html README.md
git commit -m "Add breathing rate interactive visualization"

# 关联远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/breathing-rate-monitor.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

然后按照方法一的步骤 3 开启 GitHub Pages。

## 📝 在飞书文档中使用

### 插入方式 1：直接链接

1. 在飞书文档中输入：`点击查看交互式呼吸频率图表`
2. 选中文字 → 按 `Ctrl+K`
3. 粘贴 GitHub Pages 链接
4. 用户点击后在新标签页打开

### 插入方式 2：网页卡片（如果飞书支持）

1. 在飞书文档中输入 `/网页`
2. 粘贴 GitHub Pages 链接
3. 可直接在文档内预览（需要管理员权限）

## 🔄 更新数据

修改 `breathing_rate_interactive.py` 中的数据生成逻辑，重新运行：

```bash
python breathing_rate_interactive.py
```

然后重新上传 HTML 文件到 GitHub 即可。

## 📊 数据说明

- **时间范围**：22:00 - 06:00（8小时）
- **采样率**：1Hz（每秒一个数据点）
- **数据点数**：28,800 个
- **呼吸频率**：模拟数据，范围 16-27 BPM，均值 20 BPM

## 🛠️ 技术栈

- **Plotly.js**：交互式图表库
- **Python**：数据生成和处理
- **NumPy & SciPy**：信号处理
- **GitHub Pages**：免费静态网站托管

## 📄 许可证

MIT License
