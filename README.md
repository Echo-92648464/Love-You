# 爱心动画网站 ❤️

这是一个带有精美爱心粒子动画效果的静态网页，可以轻松部署到GitHub Pages上。

## 📱 功能特性

- 💖 动态爱心粒子效果，带有名字定制功能
- 📱 完全响应式设计，适配各种屏幕尺寸
- 🌐 优化的性能，移动设备自适应
- 🎨 现代化UI设计，平滑的动画效果
- 🚀 一键部署到GitHub Pages

## 🚀 部署到GitHub并配置Pages

### 准备工作

1. 在GitHub上创建一个新的仓库
2. 将本项目的所有文件上传到你的仓库

### 方法一：通过GitHub网页界面上传（简单方式）

是的，你可以直接将文件夹中的文件拖到GitHub仓库中：

1. 进入你的GitHub仓库页面
2. 点击仓库主页面上方的`Add file`按钮，选择`Upload files`
3. 现在你可以：
   - 将本项目文件夹中的所有文件直接拖放到上传区域
   - 或者点击`choose your files`按钮手动选择文件
4. 下拉到页面底部，添加提交信息（如"上传爱心动画网站文件"）
5. 点击`Commit changes`按钮完成上传

**注意事项：**
- GitHub网页界面最多支持同时上传100个文件
- 文件大小总和最好不要超过25MB
- 确保上传所有必要文件（HTML、CSS、JavaScript以及配置文件）

### 方法二：使用Git命令行（推荐方式）

```bash
# 在本地项目文件夹中执行以下命令
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

### 为什么需要配置GitHub Pages？

**重要说明：** 仅将文件上传到GitHub仓库是不足以通过网址直接访问HTML文件的。GitHub仓库默认只提供代码存储和版本控制功能，不会自动将HTML文件作为网站提供访问。

要让你的HTML文件能够通过网址访问，你需要配置GitHub Pages服务，这是GitHub提供的免费静态网站托管服务。

### 配置GitHub Pages步骤

1. 在GitHub上手动配置Pages：
   - 进入GitHub仓库的`Settings` > `Pages`
   - 在`Source`部分，选择`main`或`master`分支
   - 选择根目录（`/(root)`）
   - 点击`Save`

2. 等待部署完成（约1-2分钟），GitHub会在页面上显示可访问的网址

3. 访问你的网站：网址格式通常为 `https://你的用户名.github.io/你的仓库名/`

**工作原理：** 配置GitHub Pages后，GitHub会自动检测仓库中的HTML文件，并将其部署为静态网站。如果你有多个HTML文件，GitHub会默认显示名为`index.html`的文件。由于我们的主文件名为`爱心代码.html`，访问网站时需要在URL后添加文件名，或者将其重命名为`index.html`以实现直接访问。

## ✨ 自定义修改

### 修改爱心中间的文字

编辑`爱心代码.html`文件，找到以下代码段并修改名字：

```html
<span class="text">
    I LOVE U
    <div>祝</div>
    <div>这里写名字❤！！！</div>  <!-- 修改这里的名字 -->
</span>
```

### 添加背景音乐（可选）

1. 将音频文件（如MP3格式）放在项目根目录
2. 取消`爱心代码.html`文件中音频相关代码的注释并修改文件名：

```html
<!-- <audio autoplay loop> -->
<!--     <source src="your-audio-file.mp3" type="audio/mpeg"> -->
<!--     您的浏览器不支持音频元素 -->
<!-- </audio> -->
```

## 📋 技术细节

- 纯HTML5 + CSS3 + JavaScript实现
- 使用Canvas API创建粒子动画效果
- 响应式设计，支持桌面和移动设备
- 自动性能优化，根据设备性能调整粒子数量和速度

## 🖼️ 本地预览

直接在浏览器中打开`爱心代码.html`文件即可本地预览效果。

## 📄 许可证

本项目采用MIT许可证。

---

制作于 ❤️ 祝您使用愉快！