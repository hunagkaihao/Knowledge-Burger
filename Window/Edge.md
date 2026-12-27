# 1. 点击浏览器默认全屏

右键桌面 Edge 快捷方式 → **属性** → 在"目标"一栏，把 `--source-shortcut-location=taskbar` **删掉**，替换成下面其中一种：

**方案一：沉浸式全屏（推荐用于展示/看板场景）**

```
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --kiosk "https://你的网址" --edge-kiosk-type=fullscreen
```

无边框、无地址栏，只能按 `Alt+F4` 退出

**方案二：普通全屏（可 F11 退出）**

```
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --start-fullscreen "https://你的网址"
```

按 `F11` 即可退出全屏

注意：设置普通全屏后，若点击浏览器没有完全全屏则 **Edge 的“启动增强”（Startup Boost）功能在后台拦截了启动命令**。

## **关闭 Edge 的“启动增强”（关键）**

1. 打开 Edge 浏览器，在地址栏输入 `edge://settings/system` 并回车。

2. 找到 **“启动增强”**（Startup boost）选项，将其**关闭**。

   ![](D:\Project\Knowledge-Burger\Picture\Window\Edge\启动增强.jpg)

3. 关闭后，**彻底退出 Edge**（建议在任务管理器中确认没有 msedge.exe 进程残留）。

   ![](D:\Project\Knowledge-Burger\Picture\Window\Edge\启动增强2.jpg)