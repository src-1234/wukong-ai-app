# 悟空 · AI 工作平台（Android）

仿「悟空，AI工作平台」界面的安卓 AI 对话应用，安装即用，无需任何配置。

## 下载安装
前往 Releases 下载最新 `wukong-ai-v1.3.0.apk`，手机上允许「安装未知来源应用」后安装。
包名 `com.wukong.aiwork`，Android 5.0+，v1+v2+v3 签名。

## v1.3.0 更新
- 对话主线路为 **GitHub Models**（GPT-4o mini / GPT-4o / DeepSeek R1），可连续多轮，不再有 45 秒等待
- 主线路异常时自动回落 Pollinations 免密钥通道（约 45 秒 1 次）
- 新建对话图标改为「气泡 + 加号」，与参考图一致
- 设置内无 token 输入框；如需自建中转，可在「接口线路」填入 OpenAI 兼容中转地址

## 功能
- 首页：新对话、对话历史抽屉、标准/高级模式切换、模型切换、+ 读图、⚡ 换模型
- 对话：用户绿色圆形「我」头像 + 绿底气泡；AI 小猴头像 + 白气泡；Markdown 渲染
- 历史：会话可回看、可删除；未登录先弹登录页
- 登录：邮箱 / 手机号（60s 验证码）/ 钉钉扫码（演示流程，二维码自动刷新）

## 中转（可选）
`worker.js` 为 Cloudflare Worker 中转源码：真实密钥放 Worker 环境变量，App 只连中转地址。
部署后在 App「设置 → 接口线路」填写 `https://<你的worker>.workers.dev/v1/chat/completions`。

## 技术栈
WebView 界面（HTML/CSS/JS）+ 原生网络层（HttpURLConnection，规避跨域）；
构建：aapt2 + javac + d8 + apksigner（无 Gradle）。

## 说明
个人学习/试用 Demo，界面风格参考钉钉/阿里相关产品，与官方无任何关联。
