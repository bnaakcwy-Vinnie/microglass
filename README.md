# Microglass · 微观透影

[English](#english)　·　[下载与版本](https://github.com/bnaakcwy-Vinnie/microglass/releases)　·　[查看绘制规则](skills/microglass/SKILL.md)

用一张参考图和一句描述，画出轻透的细胞、菌体与微观场景。边缘的颜色稍浓，向内渐淡。两层薄膜相遇时，重叠处自然加深。

<p align="center">
  <img src="https://github.com/user-attachments/assets/185b26d5-efcc-49ff-8094-6ff89db8de13" width="32%" alt="珊瑚粉红细胞沿薄荷蓝血管流动">
  <img src="https://github.com/user-attachments/assets/8f7a5565-6114-4121-9acf-f4ce4497de4f" width="32%" alt="浅青色神经元和淡紫色树突">
  <img src="https://github.com/user-attachments/assets/3cbe9727-c6bf-49b1-b23a-c5a051d938be" width="32%" alt="中性粒细胞的淡紫色分叶核">
</p>

<p align="center">红细胞 · Erythrocytes　 /　神经元 · Neuron　 /　中性粒细胞 · Neutrophil</p>

## 试画一张

> 用 Microglass 画一张 16:9 的登录页插画。血管从右下向右上弯曲，几枚珊瑚粉红细胞在管腔里错落排列。左侧 45% 留纯白，方便放表单。只画插画。

想换一个主题，保留画幅和留白方向，把血管替换成一枚向上舒展的神经元。想做系列，固定色彩和构图，每次只改变姿态或观察角度。

## 安装

只想试一张？打开 [SKILL.md](skills/microglass/SKILL.md)，选一张相近的参考图，和上面的提示词一起发给支持参考图的图像生成工具。

- **ChatGPT 网页版**　从 [Releases](https://github.com/bnaakcwy-Vinnie/microglass/releases) 的 Assets 下载 `Microglass.zip`。如果账号提供 ZIP 导入功能，在「插件」中选择「添加 ZIP 文件」，选择刚下载的文件。请使用上面的插件包，GitHub 的 **Code → Download ZIP** 包含整个仓库。
- **Codex**　将 [skills/microglass](skills/microglass) 整个文件夹复制到项目的 `.agents/skills/` 下。确认文件路径为 `.agents/skills/microglass/SKILL.md`。在新会话输入 `$microglass 画一枚带鞭毛的蓝绿色杆菌`。

出图需要能读取参考图并生成图像的工具。仅支持文字的环境会返回提示词。示例为 AI 生成的概念插画，颜色和比例经过艺术处理。

## 从同一套配色出发

| 带鞭毛的杆菌 · Rods | 链球菌 · Streptococci |
| :--- | :--- |
| ![两枚带鞭毛的短杆菌](https://github.com/user-attachments/assets/c0a27396-a9b0-4002-bf02-069533275a56) | ![弧形排列的链球菌](https://github.com/user-attachments/assets/41bdb45a-0ce9-413e-ab8f-eb8e3abdb706) |
| 画两枚朝向错开的短杆菌，各伸出一根渐细的鞭毛，末端完整入画。 | 画一条由近似等径的球菌组成的 S 形短链，接触处稍深，四周留白。 |

## English

Microglass is an illustration skill for drawing cells and microbes in translucent pastels. Start with one of [five visual references](skills/microglass/SKILL.md). The [drawing instructions](skills/microglass/SKILL.md) explain how to preserve the subject’s shape while carrying the palette and fine matte grain into a new composition.

> Draw a single neuron on white in a 3:4 portrait. Let delicate mint dendrites spread into the upper half. Curve one long axon toward the lower left and keep every tip in frame.

### Get started

- **ChatGPT on the web** — Download `Microglass.zip` from the assets under [Releases](https://github.com/bnaakcwy-Vinnie/microglass/releases). Where available, choose **Plugins → Add ZIP file** and select that file. GitHub’s source archive includes extra files and a wrapper directory.
- **Codex** — Copy the entire [microglass folder](skills/microglass) into your project's `.agents/skills/` directory. Start a new session and try `$microglass Draw a chain of pale lilac bacteria on white.`
- **Other image tools** — Attach a single reference image and describe the subject, framing and space you want to leave for text.

Rendering requires an image tool that accepts visual references. Text-only sessions return a prompt. The AI-generated examples use stylized colors and proportions for conceptual illustration.

[ChatGPT plugin guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Codex skills](https://developers.openai.com/codex/skills)
