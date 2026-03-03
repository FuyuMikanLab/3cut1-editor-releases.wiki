# 3cut1-editor

## 使用说明

### 导入方式
目前有三种导入方式

#### 1. 本地推理出字幕并导入
- 适用于：音频文件✅｜字幕文件🈚️
- 需要本地下载模型，使用tiny还是large丰俭由人。
- ~~模型下载地址：https://huggingface.co/ggerganov/whisper.cpp/tree/main~~ ~~已经不再使用ggml模型~~
- 模型下载地址：https://huggingface.co/openai/models?search=whisper

#### 2.使用API提取字幕并导入
- 适用于：音频文件✅｜字幕文件🈚️
- [火山引擎-大模型录音文件识别API](https://www.volcengine.com/docs/6561/1840838) 初次使用有一定时长的免费额度。
- 1. 目前使用的是闲时版API，如果需要标准版API（更贵）/极速版API（更贵），请自行在config.yaml中修改`resource_id`
- 2. 调用API之前，需要填写用户凭证，如何在火山中找到自己的用户凭证请参考[控制台使用FAQ](https://www.volcengine.com/docs/6561/196768)

#### 3. 直接导入
- 适用于：音频文件✅｜字幕文件✅
- 1. 使用b站视频下载插件+b站字幕下载插件，下载对应的录播文件+字幕文件，然后直接导入。小工具具体就不在这里说了。
- 2. 最经济，最省钱，推荐。