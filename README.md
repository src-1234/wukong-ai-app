# 悟空 · AI 工作平台（Android）

仿「悟空，AI工作平台」界面的安卓 AI 对话应用，安装即用，无需任何配置。

## 下载安装
Releases 里下载最新 `wukong-ai-v1.5.0.apk`，允许「安装未知来源应用」后安装。
包名 `com.wukong.aiwork`，Android 5.0+，v1 + v2 + v3 签名。

## v1.5.0
- 主线路恢复为 **GitHub Models**（`models.github.ai`），token 内置在原生层，界面与设置里都没有入口，APK 内也搜不到明文
- 主线路若拿不到有效回答，自动由授权线路接力，用户侧无感、无需等待
- 每条回复下方标注真实线路：`GitHub Models · GPT-4o mini` / `授权线路 · GPT-5.4 nano`
- 设置 →「线路自检」分别列出两条线路的真实返回

### 为什么 GitHub Models 现在不出答案
用带 `models: read` 权限的 GITHUB_TOKEN，在 GitHub 官方 runner 上实测：

| 接口 | 结果 |
|---|---|
| `GET models.github.ai/catalog/models` | 200 · text/plain · 4 字节 `OK` |
| `POST models.github.ai/inference/chat/completions` | 200 · text/plain · 4 字节 `OK` |

DNS 把 `models.github.ai` 解析到 github.com 的 IP（140.82.113.21），返回的不是 JSON。说明该推理域名当前不提供模型服务。App 因此把 GitHub Models 作为第一优先尝试，拿不到回答再接力。

## 功能
- 首页：新对话（气泡+加号）、对话历史、标准/高级模式、+ 读图、⚡ 换模型
- 对话：用户绿色圆形「我」+ 绿底气泡；AI 小猴头像 + 白气泡；Markdown；多轮上下文
- 历史：回看、删除；未登录先弹登录页
- 登录：邮箱 / 手机号（60s 验证码）/ 钉钉扫码（流程演示）

## 技术栈
WebView 界面 + 原生网络层（HttpURLConnection，按域名注入授权，规避跨域）；
构建：aapt2 + javac + d8 + zipalign + apksigner（无 Gradle）。

## 说明
个人学习/试用 Demo，与钉钉、阿里、GitHub 官方均无关联。
