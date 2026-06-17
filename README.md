# 城市记忆之窗（City Memory Window）毕业设计 Demo

一个面向原创 IP 创作者、城市文化展陈与路人互动的数字创作者窗口系统。

项目核心理念：**从生活的窗，到展示的窗，再到连接的窗。**

AI 在本项目中不是替代创作者，而是辅助创意产生：收集故事、整理灵感、推荐参考内容、陪伴互动，最终作品仍由创作者完成。

## 技术栈

- React
- Vite
- TypeScript
- Tailwind CSS
- Framer Motion
- 豆包 API / OpenAI 类 Responses API 调用方式
- 浏览器 SpeechRecognition 语音输入
- 浏览器 TTS 语音朗读
- MediaPipe Hand Tracking 预留接入位

## 已实现功能

### 1. 数字 IP 互动

角色：阿布（Abu）

设定：城市记忆收集员、温暖、好奇、喜欢听故事、熟悉上海街区文化。

支持：

- 点击麦克风进行语音输入
- 调用豆包 API 获取回复
- 未配置 API Key 时自动使用本地模拟回复，方便毕业设计演示
- 浏览器 TTS 自动朗读
- 聊天记录显示在右侧对话框

### 2. 城市故事播放

`Story Library` 使用 JSON 数据管理故事：

- `title`
- `author`
- `district`
- `keywords`
- `content`

用户输入“讲一个四川北路的故事”后，系统会自动匹配故事、显示标题/作者/正文，并语音播放。

### 3. AI 灵感助手

创作灵感收集器支持输入：

- 日记
- 回忆
- 一句话
- 城市见闻

输出：

- 灵感关键词
- 情绪氛围
- 城市文化元素
- 可进一步调研方向

注意：本模块不会生成图片，也不会替代创作者完成最终作品。

### 4. 创作者约稿系统

支持填写：

- 名称
- 联系方式
- 故事内容
- 需求说明
- 参考图片上传入口

生成委托订单，订单状态包括：

- 待接单
- 创作中
- 已完成

同时展示创作者主页、作品集、擅长风格与接单状态。

### 5. 手势交互

已实现摄像头调用与演示级交互按钮：

- 向左挥手：上一个商品
- 向右挥手：下一个商品
- 点赞：收藏商品
- 握拳：加入购物车

页面包含识别框与骨骼线可视化。MediaPipe Hand Tracking 的正式模型接入位置已预留在 `GestureProductShowcase.tsx`。

### 6. 数字窗户动画

页面初始状态为关闭的数字窗户。

点击“打开窗户”后动画顺序：

1. 顶部雨棚向上展开
2. 前方展示板向下翻开
3. 内部灯光点亮
4. 数字 IP 出现
5. 商品区域出现
6. 故事区域出现

视觉风格参考苹果官网产品展示与现代博物馆数字展陈。

### 7. 文创商品展示

展示：

- 徽章
- 明信片
- 挂件
- 小册子

支持切换浏览、查看详情、收藏、加入购物车。

## 资源路径

请将素材放在：

```text
public/封面.gif
public/数字形象.jpg
public/商品图/
public/四川北路版画/
```

当前代码已接入的示例资源包括：

```text
public/商品图/手办.png
public/商品图/明信片.png
public/商品图/挂件1.png
public/商品图/贴纸1.png
public/四川北路版画/九州商厦.jpg
public/四川北路版画/中共“四大”史料陈列馆.jpg
public/四川北路版画/老电影咖啡馆(花园住宅).jpg
```

## 运行方式

安装依赖：

```bash
npm install
```

启动开发环境：

```bash
npm run dev
```

构建：

```bash
npm run build
```

## 豆包 API 配置

出于安全原因，不建议把 API Key 写进前端代码。

请在项目根目录创建 `.env`：

```env
VITE_DOUBAO_API_KEY=你的豆包APIKey
```

如果不配置，系统会自动使用本地模拟回复，不影响毕业设计现场演示。

## 主要文件结构

```text
src/
  components/
    demo/
      AbuChat.tsx
      CommissionSystem.tsx
      DigitalWindow.tsx
      GestureProductShowcase.tsx
      InspirationCollector.tsx
      StoryLibrary.tsx
  data/
    demoData.ts
    mockData.ts
  lib/
    doubao.ts
  pages/
    GraduationDemo.tsx
```

## 后续扩展建议

- 将豆包 API 调用迁移到后端代理，避免前端暴露密钥
- 正式接入 MediaPipe Hands，替换演示按钮逻辑
- 增加真实订单数据库
- 增加创作者登录与内容上传
- 增加线下互动售卖墙设备状态同步
