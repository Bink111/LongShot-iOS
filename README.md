# 长截图（LongShot）· iOS

一款专注于**原图画质、全程无压缩**的 iOS 长截图 / 长图手动拼接工具，全面适配 **Apple iOS 26 Liquid Glass** 液态玻璃设计语言（向下兼容 iOS 16+）。

> 前往右侧 **[Releases](../../releases)** 下载最新的无签名版 `LongShot-unsigned.ipa`。

---

## 应用首页

极简双入口设计，打开即见「新建项目」「项目历史」两大 Liquid Glass 卡片与右下角圆形设置入口，随时一键开始拼接或继续编辑历史项目。

<p align="center">
  <img src="images/01-home.png" alt="应用首页" width="260" />
</p>

---

## 核心功能与界面展示

### 1. 隐私友好的原图导入与自动排序
- 调用 iOS 14+ 系统独立进程选图组件 **`PHPickerViewController`**，支持一次性多选照片，无需授予完整相册权限即可选图。
- 直接拷贝相册中的原始文件字节（HEIC 保持 HEIC，不偷偷转码为 JPEG）。
- 默认读取图片 EXIF 拍摄时间（精确到毫秒与时区），按**从旧到新**自动排列；也可以在「排列顺序」页随时按时间重排、倒序、追加图片或手动拖动排序。

<p align="center">
  <img src="images/02-arrange.png" alt="排列顺序" width="260" />
</p>

### 2. 精准手动衔接裁剪 + 双指缩放与旋转
- **上下分屏衔接**：上半屏显示上一张图片底部，下半屏显示下一张图片顶部，中间为半透明衔接线与 `↑↓` 确认按钮。
- **精细对齐**：单指拖动微调裁切边界，右侧提供 `1px` 逐像素精调按钮；点击中间 `↑↓` 确认本组衔接并自动进入下一组。
- **双指手势变换**：
  - 两根手指张开 / 收拢：围绕双指中心平滑放大 / 缩小选中的图片（`25% ~ 500%`）。
  - 两根手指顺时针 / 逆时针转动：右转 / 左旋选中的图像（支持 90° 快捷旋转与一键复原）。
  - 经过 `100%` 或 `0° / ±90°` 时提供触感反馈与微距吸附。
- **配套工具**：内置「单张裁剪」（单独裁去状态栏/底栏）与「拼接实时预览」，所见即所得。

<table>
  <tr>
    <td align="center">
      <img src="images/03-seam-crop.png" alt="衔接裁剪" width="240" /><br />
      <sub><b>衔接裁剪</b> · 双指缩放/旋转 + 1px 精调</sub>
    </td>
    <td align="center">
      <img src="images/04-single-crop.png" alt="单张裁剪" width="240" /><br />
      <sub><b>单张裁剪</b> · 独立首尾裁切</sub>
    </td>
    <td align="center">
      <img src="images/05-preview.png" alt="拼接预览" width="240" /><br />
      <sub><b>拼接预览</b> · 无缝长图实时预览</sub>
    </td>
  </tr>
</table>

### 3. 全程不压缩 · 多格式导出（图片 & PDF）
- 导入直接拷贝相册原始文件，按原始像素拼接，输出宽度取最宽图片，任何图片都不会被缩小；支持 Display P3 广色域与 16 位色深。
- **图片格式**：支持 **原格式 / HEIC / JPEG / PNG**（PNG 完全无损；HEIC / JPEG 采用最高质量 `1.0` 编码）。
- **文件格式**：单独归类的 **PDF 单页长文档**，分段无损嵌入原图像素，不受 JPEG 国际标准 `65535 px` 高度上限限制，适合超长图阅读、打印与归档。
- 导出前支持全屏缩放预览（图片与 PDF 均支持），分享、导出到相册、导出到「文件」App 复用同一个原始导出文件，杜绝二次压缩。

<p align="center">
  <img src="images/06-export.png" alt="导出设置" width="260" />
</p>

### 4. Liquid Glass 与个性化设置
- 全面适配 **iOS 26 Liquid Glass** 液态玻璃视觉与交互，在 iOS 16–18 上自动优雅降级为毛玻璃质感。
- 支持实时预览并自定义拼接提示框与上下箭头按钮的**透明度**（`10% ~ 100%`，精度 `1%`，默认 `50%`）、**线条粗细**（`0.5 ~ 4 pt`，精度 `0.25 pt`，默认 `2 pt`）与**颜色**（支持任意取色与 7 种快捷预设色）。
- 支持自定义默认导出格式、文件名格式模板、查看「画质保障」Liquid Glass 说明弹窗以及管理本地项目存储空间。

<table>
  <tr>
    <td align="center">
      <img src="images/07-settings-indicator.png" alt="拼接提示框自定义设置" width="250" /><br />
      <sub><b>导入与提示框自定义</b> · 透明度 / 粗细 / 颜色</sub>
    </td>
    <td align="center">
      <img src="images/08-settings-general.png" alt="导出与画质保障设置" width="250" /><br />
      <sub><b>导出、画质保障与存储管理</b></sub>
    </td>
  </tr>
</table>

---

## 系统要求

- **iOS 16.0 及以上**（iPhone / iPad，推荐 iOS 26 体验完整 Liquid Glass 效果）

---

## 安装说明（无签名 IPA）

本仓库 **[Releases](../../releases)** 提供的是**无签名版 `LongShot-unsigned.ipa`**，可通过以下方式安装到 iPhone：

1. **Sideloadly（推荐，支持 Mac / Windows，免费 Apple ID 即可）**
   - 下载最新 Release 中的 `LongShot-unsigned.ipa`。
   - 数据线连接 iPhone 到电脑，打开 Sideloadly，将 `.ipa` 拖入窗口，填入你的 Apple ID 点击 **Start** 安装。
   - 首次打开前，前往 iPhone「设置 → 通用 → VPN与设备管理」信任证书，并在「设置 → 隐私与安全性 → 开发者模式」开启开发者模式。
2. **AltStore / SideStore**
   - 导入 `LongShot-unsigned.ipa` 并使用个人 Apple ID 签名安装。
3. **TrollStore（适用于支持巨魔商店的设备）**
   - 直接在手机上用 TrollStore 打开 `LongShot-unsigned.ipa` 即可永久安装。
4. **个人 / 开发者证书重签**
   - 使用自有证书签名工具对 `LongShot-unsigned.ipa` 重签后安装。
