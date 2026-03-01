# Autoph 官网

该目录是 `Autoph` 图像编辑 Agent 的静态官网源码，包含产品介绍、隐私协议与用户协议。

## 页面说明

- `index.html`：官网主页（功能介绍精简版）
- `privacy.html`：隐私协议（明确“不上传图片内容”原则）
- `terms.html`：用户协议
- `styles.css`：公共样式
- `script.js`：导航交互脚本

## 设计约束

- 不放下载链接模块
- 不放图标展示模块
- 不放联系人信息
- 功能描述保持克制，不做夸张宣传

## 本地预览

在 `website` 目录执行：

```bash
python -m http.server 8000
```

然后访问：`http://localhost:8000`
