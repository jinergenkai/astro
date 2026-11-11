---
title: "Terminal Setup Wiki Phase 3 — tmux: Nhiều Terminal Trong 1 SSH Session"
pubDatetime: 2026-11-11T09:00:00.000+07:00
description: "Dùng tmux để mở nhiều terminal trong 1 kết nối SSH, sống sót qua mất mạng, phím tắt 1-chạm không cần nhớ Ctrl+b, theme status bar powerline gọn gàng."
tags: [linux, terminal, tmux, ssh, productivity]
lang: "vi"
subject: "other"
difficulty: "beginner"
draft: false
featured: false
---

# 🖥️ tmux Cho Dev Lười Nhớ Phím — 1 SSH Session, Nhiều Terminal

> Bài này là Phase 3 của [Terminal Setup Wiki](/notes/setup-terminal) — phần tmux. Đọc bài gốc trước nếu chưa có Nerd Font + Zsh, vì theme status bar ở đây cần font đó để hiện đúng icon/mũi tên.

## Table of contents

## 1. Bối cảnh — Vì sao cần tmux

SSH vào server rồi muốn mở thêm vài terminal nữa? Hai cách:

|Cách|Nhược điểm|
|---|---|
|Mở thêm tab/profile SSH mới|Mỗi tab = 1 kết nối SSH riêng. Rớt mạng = mất hết, phải gõ lại path, lại chạy lệnh đang chạy|
|**tmux**|1 kết nối SSH, bên trong tmux tự quản lý nhiều "terminal". Rớt mạng → tmux vẫn sống trên server, mở lại là thấy nguyên|

Windows OpenSSH không có `ControlMaster` (multiplexing nhiều tab qua 1 connection) như Linux/macOS, nên với máy Windows, **tmux là cách duy nhất** để có nhiều terminal mà không mở nhiều kết nối SSH.

## 2. Cài tmux

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install tmux -y

# Fedora
sudo dnf install tmux -y

# Arch
sudo pacman -S tmux

# Kiểm tra
tmux -V
```

## 3. Vấn đề với tmux mặc định: phải nhớ Ctrl+b

Mặc định, mọi phím tắt tmux đi qua **prefix key** `Ctrl+b` trước — ví dụ tạo window mới là `Ctrl+b` rồi thả tay, rồi `c`. Khó nhớ, chậm.

Cách né: bind phím tắt **không cần prefix** (`bind -n` — tmux gọi là bind vào "root key table"), dùng `Alt` làm modifier. Bấm là chạy ngay, không cần giữ `Ctrl+b` trước.

> ⚠️ Né các tổ hợp Windows Terminal / OS đã dùng (`Alt+mũi tên trái/phải` để đổi tab trong vài app, `Ctrl+Shift+...`) để không bị đè phím.

## 4. Window vs Pane — phân biệt trước khi cấu hình

Hai khái niệm dễ nhầm:

|Khái niệm|Là gì|Giống như|
|---|---|---|
|**Window**|1 "màn hình" tmux, có thể chứa 1 hoặc nhiều pane|1 tab trình duyệt|
|**Pane**|1 ô khi chia màn hình trong cùng 1 window|1 ô khi split màn hình trong IDE|

`Alt+1/2/3...` chuyển **window**. `Alt+mũi tên` chuyển **pane**. Hai bộ phím khác nhau, không lẫn.

## 5. File config hoàn chỉnh — `~/.tmux.conf`

```bash
set-option -g default-shell /usr/bin/zsh
set -g default-command /usr/bin/zsh

set -g mouse on
set -g set-clipboard on
set -g history-limit 50000
set -g base-index 1
setw -g pane-base-index 1
set -sg escape-time 10
set -g default-terminal "tmux-256color"
set -g renumber-windows on

# one-touch keys, no Ctrl+b needed
bind -n M-n new-window -c "#{pane_current_path}"
bind -n M-\\ split-window -h -c "#{pane_current_path}"
bind -n M-- split-window -v -c "#{pane_current_path}"
bind -n M-1 select-window -t 1
bind -n M-2 select-window -t 2
bind -n M-3 select-window -t 3
bind -n M-4 select-window -t 4
bind -n M-5 select-window -t 5

# nhay giua cac pane (o chia) bang phim, khong can chuot
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

# theme powerline, chi dung mui ten (can JetBrainsMono Nerd Font ben client)
set -g status-style "bg=colour235,fg=colour250"
set -g status-left-length 20
set -g status-right-length 60

set -g status-left "#[fg=colour250,bg=black,bold] 😎 Jiner #[default]"

setw -g window-status-format " #I:#W "
setw -g window-status-current-format "#[fg=colour235,bg=colour114,bold] #I:#W #[fg=colour114,bg=colour235]#{?window_end_flag,,}#[default]"

set -g status-right "#[fg=colour114,bg=colour235]#[fg=colour235,bg=colour114,bold] ⌥ 1·2·3 win  ⌥ \|- split  ⌥ ←↑↓→ pane #[default]"

set -g pane-border-style "fg=colour238"
set -g pane-active-border-style "fg=colour114"
```

> 💡 Sau khi tạo/sửa file, apply ngay không cần mở SSH lại: `tmux source-file ~/.tmux.conf`

### Giải thích từng phần

|Dòng|Tác dụng|
|---|---|
|`default-shell` / `default-command`|Mỗi pane mới mở thẳng vào Zsh (nếu bạn đã setup ở [bài trước](/notes/setup-terminal))|
|`mouse on`|Click để chuyển pane, kéo để resize, cuộn để xem lại lịch sử|
|`set-clipboard on`|Bôi đen trong tmux → copy luôn vào clipboard hệ điều hành|
|`escape-time 10`|Giảm độ trễ khi gõ phím Alt/Esc — mặc định tmux chờ lâu hơn, gây giật khi dùng Vim trong pane|
|`renumber-windows on`|Đóng window giữa danh sách → các window sau tự đánh lại số, không bị nhảy cóc (1, 3, 4 → 1, 2, 3)|
|`bind -n M-...`|Bind vào root key table — phím chạy ngay, không cần `Ctrl+b`|

## 6. Theme status bar

Nguyên tắc: **chỉ icon/mũi tên có nghĩa, không nhồi cho đẹp**.

- Khối **"😎 Jiner"** bên trái: nền đen, chữ xám — chỉ để biết đang ở đúng server.
- **Window đang chọn**: nổi bật nền xanh, có mũi tên đuôi nhọn phía sau — nhưng **tự ẩn mũi tên** nếu nó đang là window cuối cùng trong danh sách (dùng biến có sẵn của tmux `#{window_end_flag}`), vì mũi tên chỉ vào khoảng trống thì vô nghĩa.
- Góc phải: hint phím dùng ký hiệu `⌥` (ký hiệu phím Alt/Option, quen mắt dev) thay vì chữ dài dòng.

> ⚠️ Mũi tên dùng ký tự Nerd Font (`U+E0B0`). Phải cài **JetBrainsMono Nerd Font** (hoặc font Nerd khác) ở máy đang mở terminal (client), không phải ở server — font chỉ cần đúng phía hiển thị.

## 7. Session sống sót qua mất mạng

Thay vì `ssh user@host` xong gõ `tmux` mỗi lần, dùng:

```bash
tmux new -A -s main
```

- `-s main`: đặt tên session là `main`
- `-A`: **attach nếu đã có session `main`, tạo mới nếu chưa** — lệnh này luôn an toàn, gõ lại bao nhiều lần cũng không tạo trùng session

Alias tắt trên server, gõ `tmus` là vào/attach ngay:

```bash
echo "alias tmus='tmux new -A -s main'" >> ~/.zshrc
```

## 8. Windows Terminal profile (phía máy client)

Settings → mở file JSON → thêm profile:

```json
{
    "name": "jiner-server (tmux)",
    "commandline": "ssh user@host -t \"tmux new -A -s main\"",
    "icon": "🖥️",
    "fontFace": "JetBrainsMono Nerd Font"
}
```

Mở profile này là vào thẳng server và tự attach session — kể cả sau khi rớt mạng hoặc đóng cửa sổ Windows Terminal, mở lại profile là thấy mọi thứ còn nguyên.

## 9. Cheatsheet

```
┌───────────────────────────────────────────────────────┐
│                  TMUX CHEATSHEET                       │
├───────────────────────────────────────────────────────┤
│                                                       │
│  WINDOW (tab)                                         │
│    Alt+n            Mở window mới                     │
│    Alt+1..5         Chuyển sang window 1..5           │
│                                                       │
│  PANE (o chia man hinh)                               │
│    Alt+\            Chia doc                          │
│    Alt+-            Chia ngang                        │
│    Alt+<-/->/↑/↓    Chuyen giua cac pane              │
│    Click chuot       Chuyen pane (mouse on)            │
│                                                       │
│  SESSION                                              │
│    tmus / tmux new -A -s main    Vao / tao session    │
│    exit (trong pane)              Dong pane/window     │
│                                                       │
│  COPY/PASTE                                           │
│    Keo chuot         Copy vao clipboard Windows        │
│    Ctrl+V / chuot phai  Dan                            │
│                                                       │
└───────────────────────────────────────────────────────┘
```

## 10. Troubleshooting

### Chuột phải vào thanh dưới không hiện menu

**Nguyên nhân:** Windows Terminal mặc định dùng right-click để copy/paste, chặn sự kiện trước khi nó tới tmux.

**Fix:** giữ **Shift + chuột phải** — Windows Terminal sẽ bỏ qua hành vi paste của nó và gửi thẳng sự kiện xuống tmux.

### Mũi tên hiện ô vuông □ hoặc ký tự lạ

**Nguyên nhân:** Terminal emulator (client) chưa set đúng Nerd Font.

**Fix:** xem lại [Mục 2 bài gốc](/notes/setup-terminal#2-cài-đặt-nerd-font-làm-trước) — set font đúng tên `JetBrainsMono Nerd Font` cho đúng profile đang dùng.

### Alt+phím có đè phím của app khác trong pane không?

Có thể, nhưng hiếm. Vì bind ở **root key table** của tmux, các tổ hợp `Alt+1..5`, `Alt+n`, `Alt+\`, `Alt+-`, `Alt+mũi tên` bị tmux "nuốt" trước khi tới app đang chạy trong pane (vim, bash...). Không gây lỗi/ký tự rác, nhưng nếu app nào đó cũng dùng đúng tổ hợp này, app sẽ không nhận được phím. Readline (bash/zsh) và Vim mặc định không dùng các tổ hợp này nên thực tế ít khi đụng.

## 11. Đã thử và bỏ: copy-mode kiểu vim

Ban đầu có thử bật `setw -g mode-keys vi` để cuộn lại lịch sử terminal bằng phím vim (`hjkl`, `/`, `?`...). Bỏ vì **không áp dụng được cho các AI CLI** (Claude Code, aider...) — mấy tool đó tự vẽ lại màn hình/alternate screen buffer riêng, copy-mode của tmux không "nhìn" được vào nội dung đó. Nếu chỉ dùng shell thường thì vẫn hợp, nhưng với workflow có AI CLI thì không đáng config thêm.

---

## Tài liệu tham khảo

|Resource|Link|
|---|---|
|tmux|https://github.com/tmux/tmux|
|tmux manual|https://man7.org/linux/man-pages/man1/tmux.1.html|
|Nerd Fonts|https://www.nerdfonts.com|
