# 自定义二改说明（Custom Fork Changes）

基于上游 [Diorser/LiteMonitor](https://github.com/Diorser/LiteMonitor)（MIT 协议）的二次修改分支。
本分支聚焦 **透明任务栏（TranslucentTB 等）下的清晰渲染** 与 **全屏切换体验**。

## 修改清单

### 1. 任务栏文字在透明底下毛边/发虚 → 逐像素 alpha 清晰渲染
- **根因**：原实现用 `SetLayeredWindowAttributes` 颜色键透明，文字抗锯齿边缘（文字色与背景色的中间色）不等于颜色键，被当成不透明像素留下，形成彩色/灰白毛边。
- **修复**：改用 `UpdateLayeredWindow` 逐像素 alpha（`UpdateLayeredContent`），在独立 `Format32bppPArgb` 位图上绘制，逐行复制到 DIB 后提交。文字用 `AntiAliasGridFit` 灰度抗锯齿，不再产生毛边。
- 涉及：`TaskbarForm.cs` / `TaskbarWinHelper.cs` / `TaskbarRenderer.cs`

### 2. 字体渲染统一为灰度抗锯齿
- `ClearTypeGridFit` 在透明分层窗口上会因 RGB 子像素错位产生彩色毛边，统一改为 `AntiAliasGridFit`。
- 主界面 `UIRenderer` / `HorizontalRenderer` 也补上相同的 hint（原来主界面是"又粗又糊"的 ClearType）。
- 任务栏字体独立持有，不再共享会被全局缓存清理释放的字体对象（修复 `Parameter is not valid` 崩溃）。
- 网络上下行 🔼/🔽 等 emoji 显式使用 `Segoe UI Emoji`，避免 GDI+ 字体回退成方框。

### 3. 全屏切换秒隐秒显、不偏移、不闪烁
- 任务栏窗体作为 **纯任务栏子窗口**，跟随任务栏显隐（与系统图标一致），不做额外的全屏检测 / Hide/Show / 动画。
- 修复了切回时窗口先偏左、再弹回的随机偏移问题（去掉了一切自定义重排干预）。

### 4. 右键/点击命中修复
- 透明像素 alpha 取 `1` 而非 `0`：避免分层窗口把透明区域的鼠标命中穿透到系统任务栏（否则右键弹出的是系统"任务管理器/任务栏设置"菜单）。
- 仅在用户主动开启"鼠标穿透"时才按像素穿透，默认整个区域可正常点击/右键。

### 5. 其他
- 磁盘温度（`DISK.Temp`）等监控项可正常勾选显示到任务栏（无数量上限，默认仅勾选 6 项）。
- 任务栏顺序可在「设置 → 监控项显示」用每行 ↑↓ 自定义。

## 构建
```powershell
dotnet publish LiteMonitor.csproj -c Release -r win-x64 --self-contained false `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=false -o out
```

---
本分支为个人使用修改，与上游保持独立；如需合并请自行 cherry-pick。
