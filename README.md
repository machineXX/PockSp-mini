# PockSp 用户上位机与 V33 外壳

本项目提供 PockSp 光尺的 Windows USB 用户上位机，以及前置传感器 V33 外壳的打印文件。

## Windows 用户上位机 2.10.31

- [下载 Windows x64 EXE 2.10.31](./PockSp-Viewer-Windows-x64.exe)，双击运行。通过 USB 可自动识别单台光尺，连接多台时可按设备尾号选择 COM 口。
- [下载 2.10.31 使用说明（PDF）](./PockSp%20%E5%85%89%E8%B0%B1%E4%BB%AA%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%202.10.31.pdf) · [下载上位机源码 ZIP](./PockSp-Viewer-Source.zip)
- [主程序](./打开上位机.pyw) · [界面模块](./user_viewer_theme.py) · [MIT 许可证](./LICENSE) · [运行与构建](#source-and-build)
- [第三方许可证](./THIRD-PARTY-NOTICES.txt) · [SHA-256 校验值](./SHA256SUMS.txt)

本版适配固件 2.10.31，支持 380–760 nm 光谱、光谱大图、测光、频闪和仪器控制。「扩展测量」可查看植物光、紫外与红外、CIE 色度、显色指数和专业信息，页面按固件支持情况显示。测量结果和绘图坐标通过 USB 在本地传输，传感器校准和光谱重建在固件内完成。

## V33 前置传感器外壳

- [前壳 STL](./V33_front_shell.stl) · [后壳 STL](./V33_rear_shell.stl) · [V27 按键帽 STL](./V27_push_button.stl) · [打印说明](./打印说明_V33.txt)

前后壳各打印一件。模型单位为毫米，按 100% 导入。继续使用 V27 按钮帽。切片使用 0.4 mm 喷嘴、0.1 mm 层高和自动支撑验证，实物安装待首件试配。

作者：褪色者 kud。小红书号 `5421294625`，二维码可从上位机的「作者信息」打开。

## 社区外壳

- 林凯手绘蛋糕：[光谱仪外套壳（普通款、相机冷靴款、挂绳款，含打印说明）](./enclosures/林凯手绘蛋糕/)。
- 大雨：[测光表外壳（底壳与上盖，STEP 格式）](./enclosures/大雨/)。

<a id="source-and-build"></a>

## 源码与构建

Windows x64 用户可以直接打开 `PockSp-Viewer-Windows-x64.exe`。从源码运行请安装带 Tk 的 Python 3.9 或更高版本，然后在项目目录运行以下命令。

```bat
python -m pip install -r requirements.txt
python 打开上位机.pyw
```

## 构建 Windows x64 EXE

在 Windows 上使用带 Tk 的 64 位 Python 3.13，并在项目目录运行以下命令。

```bat
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements-build.txt
.venv\Scripts\python.exe -m PyInstaller --onefile --windowed --noupx --name PockSp-Viewer-Windows-x64 --version-file version-info.txt --add-data "author-card.png:." 打开上位机.pyw
```

构建完成后可在 `dist` 中找到 EXE。
