# kiro-claude-prompt

Đổi giao diện terminal của Claude Code cho giống Kiro CLI V3: con ma, màu tím, dòng trạng thái, và lệnh `kiro-cli claude`.

## Cài

Cần có [Claude Code](https://claude.com/claude-code) và `jq` (macOS mới có sẵn). Chạy trong Terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/dtkien-dev/kiro-claude-prompt/main/install.sh | bash
```

Mở cửa sổ Terminal mới rồi chạy `claude`. Chạy lại lệnh cài nhiều lần không sao. Muốn xem trước script làm gì thì đọc [install.sh](install.sh).

## Script thay đổi gì

- Thêm `~/.claude/mods/kiro-banner` và `~/.claude/themes/kiro.json`.
- Trong `~/.claude/settings.json`, giữ các thiết lập khác, sao lưu bản cũ ngay bên cạnh, và chỉ đổi:
  - `env.CLAUDE_CODE_PLUGIN_DIRS`: thêm đường dẫn của mod;
  - `theme`: `custom:kiro`;
  - `attribution`: để trống `commit` và `pr`, nên Claude Code **không còn tự thêm dòng ghi công** (như `Co-Authored-By: Claude`) vào commit và pull request. Muốn giữ dòng đó thì xóa khóa `attribution` sau khi cài.
- Thêm hàm `kiro-cli` vào file cấu hình của zsh hoặc bash. `kiro-cli claude` mở Claude Code, các lệnh khác vẫn chạy `kiro-cli` thật.

## Gỡ

1. Trong `~/.claude/settings.json`, xóa `theme`, `attribution` và đường dẫn `kiro-banner` trong `env.CLAUDE_CODE_PLUGIN_DIRS`, hoặc chép lại bản sao lưu.
2. Xóa `~/.claude/mods/kiro-banner` và `~/.claude/themes/kiro.json`.
3. Xóa hàm `kiro-cli` trong `~/.zshrc` (hoặc `~/.bashrc`, `~/.bash_profile`).

## Đã thử

Claude Code 2.1.358 trên macOS, Ubuntu 22.04, Ubuntu 24.04 và Fedora 45. Trên Linux mới thử phần cài đặt, chưa xem giao diện. Chưa hỗ trợ Windows; dùng WSL có thể được nhưng chưa thử.

Dự án cá nhân, không chính thức, không liên kết với Kiro hay Anthropic. Tên và hình linh vật Kiro thuộc về chủ sở hữu của chúng.
