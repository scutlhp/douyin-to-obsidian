# Douyin to Obsidian

🎯 抖音视频文案自动提取工具，一键将抖音视频转为结构化 Obsidian 笔记

## 核心功能

- ✅ **自动提取** - 支持抖音短链/分享口令智能识别
- ✅ **绕过风控** - 自动绕过抖音滑动验证码和 SSR 数据封锁
- ✅ **本地识别** - 使用 Whisper AI 本地语音识别，零 API 成本
- ✅ **结构化输出** - 自动生成带 YAML Frontmatter 的 Markdown 笔记
- ✅ **长视频支持** - 自动分段处理，支持任意时长视频

## 使用方式

```bash
# 1. 安装依赖
pip install -r scripts/requirements.txt
playwright install chromium

# 2. 运行提取
python scripts/run_extract.py "8.74 i@C.hB fBg:/ 12/21 AI教父最新论文：AGI就是泡影！ 杨立昆最新论文揭示一个残酷真相：AI平权是幻觉，未来属于会用专业化AI的人。你以为人人都能靠AI翻身？真相可能完全相反。# AI # 杨立昆 # AGI # SAI  https://v.douyin.com/celoTq0eTYU/ 复制此链接，打开Dou音搜索，直接观看视频！"
