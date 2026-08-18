# Local-AgentChat — Notepad++ AI Chat Plugin

Plugin Notepad++ tích hợp AI Chat trực tiếp trong sidebar, hỗ trợ kết nối với các LLM provider lokal và cloud.

## Tính năng chính

- **Dockable chat panel** — thanh chat dock bên phải Notepad++
- **Tự động đính kèm ngữ cảnh** — nội dung file đang mở được gửi kèm làm context cho LLM
- **Chọn đoạn code** — gửi đoạn text đang chọn hoặc khoảng dòng cụ thể làm context
- **Quét cấu trúc thư mục** — tự động quét cây thư mục project (tối đa 4 cấp) để LLM hiểu cấu trúc project
- **Quản lý thread đa file** — mỗi file có nhiều conversation thread riêng, lưu trữ persistent
- **Đa provider** — hỗ trợ LM Studio, OpenCode, Claude Code (local), OpenAI, Anthropic (cloud), và custom endpoint
- **Streaming response** — hiển thị response theo từng token, có nút Stop
- **Markdown rendering** — hiển thị code block với các nút Copy, Insert, Replace, Save
- **Tối ưu token** — tùy chọn loại bỏ markdown thừa để giảm token usage
- **Dark theme** — giao diện Catppuccin Mocha

## Hỗ trợ provider

| Provider | Loại | Default URL |
|---|---|---|
| LM Studio | Local | `http://localhost:1234/v1` |
| OpenCode | Local | `http://localhost:10999/v1` |
| Claude Code (Bridge) | Local | `http://localhost:6379/v1` |
| OpenAI | Cloud | `https://api.openai.com/v1` |
| Anthropic (Claude) | Cloud | `https://api.anthropic.com/v1` |
| Custom | — | Tùy chỉnh |

## Yêu cầu

- **Notepad++** (phiên bản mới hỗ trợ plugin)
- **Microsoft Edge WebView2 Runtime** (thường đã có sẵn trên Windows 10/11)
- **Visual Studio 2022/2025** (nếu build từ source)

## Cài đặt

### Cách 1: Dùng file có sẵn (pre-built)

1. Copy `Local-AgentChat.dll` từ `vs.proj/x64/Debug/` vào:
   ```
   %ProgramFiles%\Notepad++\plugins\Local-AgentChat\
   ```
2. Copy `chat.html` vào cùng thư mục với DLL.
3. Restart Notepad++.
4. Vào **Plugins > Local-AgentChat > Show Chat**.

### Cách 2: Build từ source

1. Mở `vs.proj/Local-AgentChat.slnx` trong Visual Studio 2022 hoặc 2025.
2. Chờ NuGet restore (tự download `Microsoft.Web.WebView2` v1.0.4129.50).
3. Chọn platform **x64** và configuration **Release**.
4. Build solution.
5. Copy file output (`Local-AgentChat.dll` + `chat.html`) vào thư mục plugins Notepad++ như trên.

## Sử dụng

1. Mở một file trong Notepad++.
2. Mở chat panel qua **Plugins > Local-AgentChat > Show Chat**.
3. Nhấn icon ⚙ (Settings) để cấu hình LLM provider.
4. Chọn provider, đặt base URL, load models, nhập API key nếu cần.
5. Bắt đầu chat — plugin tự động đính kèm nội dung file hiện tại làm context.

## Cấu trúc dự án

```
LMS-Notepad++/
├── chat.html                     # UI chính (HTML + CSS + JS)
├── license.txt                   # Giấy phép GPL v2
├── src/
│   ├── PluginMain.cpp            # Entry point DLL + export plugin
│   ├── PluginDefinition.cpp/h    # Khởi tạo plugin, menu setup
│   ├── DockingFeature/
│   │   ├── ChatDlg.cpp/h         # Core logic (~1083 dòng)
│   │   │                         #   WebView2, HTTP proxy, persistence, project tree
│   │   ├── chat.rc               # Resource dialog
│   │   └── DockingDlgInterface.h # Base class docking dialog
│   └── version.rc                # Version info (v1.0.0)
└── vs.proj/
    ├── Local-AgentChat.slnx      # Solution file (x86, x64, ARM64)
    └── Local-AgentChat.vcxproj   # MSBuild project
```

## Kiến trúc

Plugin hoạt động theo 2 lớp:

1. **C++ DLL layer** (`ChatDlg.cpp`): Xử lý Win32/COM với Notepad++, host WebView2 control, proxy HTTP qua WinHTTP, quản lý persistence, quét thư mục project.
2. **HTML/CSS/JS layer** (`chat.html`): Single-page app xử lý UI, rendering markdown, quản lý conversation, tích hợp các provider logic (OpenAI-compatible, Anthropic, streaming SSE).

Hai lớp giao tiếp qua `window.chrome.webview.postMessage` (JS → DLL) và `PostWebMessageAsJson` (DLL → JS).

## Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Ngôn ngữ | C++ (Win32/COM) + HTML/CSS/JavaScript |
| Build system | Visual Studio / MSBuild |
| WebView | Microsoft WebView2 v1.0.4129.50 |
| HTTP | WinHTTP (native Windows API) |
| Target | Windows 10+ (x64, x86, ARM64) |

## Giấy phép

[GNU General Public License v2](license.txt)
