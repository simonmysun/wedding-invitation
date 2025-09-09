# 婚礼请柬生成器

一个用于生成中文婚礼请柬的网页，支持批量生成个性化请柬并打印为 DIN A6 尺寸。示例见 [`example.pdf`](example.pdf)。

## 使用方法

### 配置婚礼信息和宾客名单

1. 编辑 [`meta.json`](meta.json) 文件，设置婚礼基本信息：
2. 编辑 [`guests.csv`](guests.csv) 文件，每行包含一组宾客信息：
  - 每行代表一张请柬上的所有宾客
  - 两字姓名中间会自动加入空格
  - 排版为最多四个三字姓名设计，其它情况需要调整样式

### 设置字体

此请柬使用“方正FW筑紫古典S明朝 简”，该字体未包含在项目中。若要使用这款字体，需从方正字库获得授权下载后放入 assets 文件夹中覆盖 FZFWZhuZGDSMCJW.TTF。

### 生成请柬

1. 运行 HTTP 服务器并用浏览器打开 `index.html`
2. 页面会自动读取配置文件和宾客名单
3. 为每组宾客生成个性化请柬
4. 自动触发打印功能

### 打印设置

- 页面尺寸：DIN A6 (148mm × 210mm)
- 打印时选择"实际大小"或"100%"缩放，设置无边距，包含背景打印

## 许可

- 本项目使用的模板库 liquidjs 以 [MIT 协议](https://github.com/harttle/liquidjs/blob/master/LICENSE)获得授权
- 示例 PDF 中使用“方正FW筑紫古典S明朝 简”字体，第一页上的“囍”字样使用“方正苏新诗柳楷”，两个字体依据[《方正字库家庭版用户许可协议》](https://www.foundertype.com/index.php/About/powerPer.html )获得授权。
- 第二页的背景图彭罗斯镶嵌使用 [Pattern Collider](https://github.com/aatishb/patterncollider ) 生成
- 第一页上的龙凤图案由 [Luby](https://luby.lu/ ) 提供，以 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed ) 发布
- 其余内容由我与大语言模型合作完成，以 [MIT 协议](LICENSE)发布