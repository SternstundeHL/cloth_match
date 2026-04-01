# 服装搭配 PWA

**目标：** 纯前端手机 APP，完成衣物抠图、自定义标签、搭配保存三大核心功能  
**技术栈：** 单页 HTML + TailwindCSS(CDN) + JS + BodyPix + Canvas + PWA

---

## ✅ Task 1: PWA 壳子与底部导航

> 让应用可安装、全屏运行，并搭建底部 Tab 切换框架

**文件：** `index.html`（主壳）、`manifest.json`、`sw.js`、`icons/*`

- ✅ 完善 manifest.json（name、icons、display:standalone）
- ✅ 注册 ServiceWorker 缓存静态资源
- ✅ 设计移动端底部导航栏（衣橱 / 编辑 / 搭配 / 我的）并切换对应视图
- ✅ 各视图占位容器（section）与路由状态管理（hash 或 data-view）

---

## ✅ Task 2: 衣物上传 & 自动抠图

> 用户拍照或从相册选图，BodyPix 自动分割衣服区域

**文件：** `index.html`（编辑页部分）

- ✅ 文件输入 + 相机调用（accept="image/*,capture=camera"）
- ✅ 加载 BodyPix 模型，对上传图执行分割，提取衣服 mask
- ✅ Canvas 显示原图 + mask 叠加，支持透明度调节预览
- ✅ 生成裁剪后 PNG（透明背景）并生成缩略图

---

## ✅ Task 3: 手动边缘微调

> 在 Canvas 上手动修补抠图边缘，加减选区

**文件：** `index.html`（编辑页部分）

- ✅ 画笔大小/硬度调节条
- ✅ 加选（白色刷）与减选（黑色刷）模式切换
- ✅ 鼠标/touch 事件在 Canvas 上实时修改 mask
- ✅ 实时预览透明背景结果
- ✅ 确认后导出最终 base64 PNG 并进入「保存衣物」弹窗

---

## ✅ Task 4: 自定义标签 & 衣物保存

> 保存衣物时输入/选择标签，支持新增自定义标签

**文件：** `index.html`（弹窗 + 衣橱页）

- ✅ 弹窗表单：名称、类别（上装/下装/鞋/配饰）、多标签输入（自动完成 + 新增）
- ✅ localStorage 结构：clothes[] = {id, name, category, tags[], dataUrl, created}
- ✅ 标签池单独数组，自动补全与去重
- ✅ 保存后跳转衣橱页并刷新列表

---

## ✅ Task 5: 衣橱展示 & 多标签筛选

> 网格展示衣物，可按类别与多标签组合实时筛选

**文件：** `index.html`（衣橱页部分）

- ✅ 顶部多选标签栏（动态读取标签池）
- ✅ 网格瀑布流卡片（缩略图 + 名称 + 标签）
- ✅ 筛选逻辑：category 与 tags 交集过滤
- ✅ 长按卡片弹出菜单：编辑名称/标签、删除、重新抠图

---

## ✅ Task 6: 搭配区 & 自动叠图

> 选择上衣/下装等后自动叠加到模特画布对应区域

**文件：** `index.html`（搭配页部分）

- ✅ 固定模特剪影背景（分上下半身区域）
- ✅ 分类选择栏（上装/下装/鞋...）拉取对应衣物列表
- ✅ 点击衣物 → 自动缩放+定位到模特对应区域（Canvas 叠加）
- ✅ 支持拖拽微调位置/缩放/层级
- ✅ 清空、撤销、重做功能

---

## ✅ Task 7: 搭配保存与历史

> 将当前画布导出为搭配图并保存方案，可离线查看

**文件：** `index.html`（搭配页 + 我的页）

- ✅ 保存按钮：生成搭配缩略图(base64) 与衣物 ID 列表
- ✅ localStorage 结构：outfits[] = {id, name, thumbnail, items[], created}
- ✅ 我的页展示搭配历史网格，点击进入详情
- ✅ 详情页可重新编辑或删除搭配
- ✅ 导出搭配图到相册（使用 Canvas.toBlob + 原生分享 API）

---

## ✅ Task 8: 响应式与体验优化

> 确保各机型全屏体验流畅，图标与启动屏完善

**文件：** `index.html` 全局样式 & 逻辑

- ✅ 适配 iOS/Android 安全区域（env-safe-area-inset）
- ✅ 图片懒加载与 IndexedDB 大图缓存（可选）
- ✅ 网络断开提示与离线友好页
- ✅ 图标、启动屏、主题色与系统状态更新