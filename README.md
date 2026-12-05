<div align="center">

<img src="./assets/header.svg" width="100%" alt="Volodymyr Shaposhnikov: Junior Software Engineer · C++ · Rust · Linux" />

<a href="https://t.me/devolods"><img src="https://img.shields.io/badge/Telegram-%40devolods-1a1b26?style=for-the-badge&logo=telegram&logoColor=7dcfff&labelColor=24283b" alt="Telegram @devolods" /></a>
<a href="mailto:volodymyrshaposhnikov1@gmail.com"><img src="https://img.shields.io/badge/Email-Write_me-1a1b26?style=for-the-badge&logo=gmail&logoColor=f7768e&labelColor=24283b" alt="Email" /></a>
<a href="https://www.linkedin.com/in/volodymyr-shaposhnikov-7898a9396/"><img src="https://img.shields.io/badge/LinkedIn-Connect-1a1b26?style=for-the-badge&labelColor=24283b&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzJkZDRiZiIgZD0iTTkgMi41aDZhMS41IDEuNSAwIDAgMSAxLjUgMS41djIuNWgtMnYtMmgtNXYyaC0yVjRBMS41IDEuNSAwIDAgMSA5IDIuNXpNMy41IDcuNWgxN0ExLjUgMS41IDAgMCAxIDIyIDl2My41aC04VjExaC00djEuNUgyVjlhMS41IDEuNSAwIDAgMSAxLjUtMS41ek0yIDE0aDh2MS41aDRWMTRoOHY0LjVhMiAyIDAgMCAxLTIgMkg0YTIgMiAwIDAgMS0yLTJWMTR6Ii8%2BPC9zdmc%2B" alt="LinkedIn" /></a>

</div>

<img src="./assets/divider.svg" width="100%" alt="" />

## 👋 About me

Hi! I'm **Volodymyr**, aka **Vardagen**. I started programming with **C++** in 2023, then moved to **Arch Linux + Hyprland** and now build my own desktop tooling in **Rust**.

I like systems-level work: talking to sockets and protocols directly instead of gluing CLIs together, automating everything with Bash, and making Linux look and behave exactly the way I want.

```rust
struct Engineer {
    name: &'static str,
    role: &'static str,
    stack: &'static [&'static str],
    daily_driver: &'static str,
    open_to_work: bool,
}

const ME: Engineer = Engineer {
    name: "Volodymyr Shaposhnikov",
    role: "Junior Software Engineer",
    stack: &["C++", "Rust", "Bash", "Lua", "Linux"],
    daily_driver: "Arch Linux + Hyprland (btw)",
    open_to_work: true,
};
```

## 🎯 What I'm looking for

A **junior / trainee** position where I can ship real code and grow next to a strong team:

| Track | What I bring |
|---|---|
| 🦀 **Rust developer** | ~9k lines of Rust + GTK4 in a desktop toolkit I use every day: IPC, Unix sockets, D-Bus, Bluetooth, raw `libc` |
| ⚙️ **C++ developer** | the language I learned to program in: OOP, STL, file I/O, a WinAPI GUI app, CMake |
| 🐧 **Linux / DevOps** | Arch as a daily driver, Bash automation, systemd, nftables, WireGuard / Tor VPN, Docker Engine API |

## 🚀 Featured projects

### 🌊 [Kabanelo design](https://github.com/Vardagenkali/Kabanelo_design): my Arch Linux desktop, as code

A complete Hyprland setup (Tokyo Night × teal) with a one-command installer and **hyprtools**: a single Rust + GTK4 (layer-shell) binary that replaces a pile of shell scripts.

- 🪟 **Window overview + Alt+Tab switcher**: window previews, drag a window to another workspace; talks to Hyprland over its UNIX socket, no `hyprctl`
- 🎧 **AirPods on Linux**: battery, noise-control modes, auto-pause when an earbud comes out, music ducking when you speak; Apple's AACP protocol over raw L2CAP Bluetooth sockets
- 📊 **Task manager**: processes, performance graphs and a Docker tab built on a hand-written Docker Engine API client over `/var/run/docker.sock`
- 🛡️ **VPN with a kill switch**: Cloudflare WARP or WARP → Tor through sing-box, nftables blocks everything outside the tunnel
- 🌌 **Live wallpapers**: aurora and fireflies with widgets for the clock, now playing (MPRIS over D-Bus), system info and a cava visualizer
- 📦 **Installer**: modular Bash steps, package lists, automatic backup of existing configs and one-command rollback

<img src="https://img.shields.io/badge/Rust-1a1b26?style=flat-square&logo=rust&logoColor=2dd4bf" alt="Rust" /> <img src="https://img.shields.io/badge/GTK4-1a1b26?style=flat-square&logo=gtk&logoColor=9ece6a" alt="GTK4" /> <img src="https://img.shields.io/badge/Hyprland-1a1b26?style=flat-square&logo=hyprland&logoColor=7dcfff" alt="Hyprland" /> <img src="https://img.shields.io/badge/Bash-1a1b26?style=flat-square&logo=gnubash&logoColor=9ece6a" alt="Bash" /> <img src="https://img.shields.io/badge/Lua-1a1b26?style=flat-square&logo=lua&logoColor=7dcfff" alt="Lua" />

<table>
<tr>
<td width="50%" valign="top">

### 🔐 [password-manager-winapi](https://github.com/Vardagenkali/password-manager-winapi)

Desktop password manager with a native Win32 GUI: generate random passwords, save, edit and delete entries. My C++ course project.

<img src="https://img.shields.io/badge/C%2B%2B17-1a1b26?style=flat-square&logo=cplusplus&logoColor=7dcfff" alt="C++17" /> <img src="https://img.shields.io/badge/Win32_API-1a1b26?style=flat-square" alt="Win32 API" />

</td>
<td width="50%" valign="top">

### 📇 [BookPhone](https://github.com/Vardagenkali/BookPhone)

Console phone book in modern C++: a class hierarchy for personal and business contacts, search by name or phone, saving to a file.

<img src="https://img.shields.io/badge/C%2B%2B20-1a1b26?style=flat-square&logo=cplusplus&logoColor=7dcfff" alt="C++20" /> <img src="https://img.shields.io/badge/CMake-1a1b26?style=flat-square&logo=cmake&logoColor=2dd4bf" alt="CMake" /> <img src="https://img.shields.io/badge/OOP-1a1b26?style=flat-square" alt="OOP" />

</td>
</tr>
</table>

## 🧰 Tech stack

<table>
<tr><td><b>Languages</b></td><td><img src="https://img.shields.io/badge/C%2B%2B-1a1b26?style=for-the-badge&logo=cplusplus&logoColor=7dcfff" alt="C++" /> <img src="https://img.shields.io/badge/Rust-1a1b26?style=for-the-badge&logo=rust&logoColor=2dd4bf" alt="Rust" /> <img src="https://img.shields.io/badge/Bash-1a1b26?style=for-the-badge&logo=gnubash&logoColor=9ece6a" alt="Bash" /> <img src="https://img.shields.io/badge/Lua-1a1b26?style=for-the-badge&logo=lua&logoColor=7dcfff" alt="Lua" /></td></tr>
<tr><td><b>Linux & infra</b></td><td><img src="https://img.shields.io/badge/Arch_Linux-1a1b26?style=for-the-badge&logo=archlinux&logoColor=7dcfff" alt="Arch Linux" /> <img src="https://img.shields.io/badge/Hyprland-1a1b26?style=for-the-badge&logo=hyprland&logoColor=2dd4bf" alt="Hyprland" /> <img src="https://img.shields.io/badge/systemd-1a1b26?style=for-the-badge" alt="systemd" /> <img src="https://img.shields.io/badge/nftables-1a1b26?style=for-the-badge" alt="nftables" /> <img src="https://img.shields.io/badge/Docker-1a1b26?style=for-the-badge&logo=docker&logoColor=7dcfff" alt="Docker" /> <img src="https://img.shields.io/badge/Git-1a1b26?style=for-the-badge&logo=git&logoColor=f7768e" alt="Git" /></td></tr>
<tr><td><b>Libs & tools</b></td><td><img src="https://img.shields.io/badge/GTK4-1a1b26?style=for-the-badge&logo=gtk&logoColor=9ece6a" alt="GTK4" /> <img src="https://img.shields.io/badge/Win32_API-1a1b26?style=for-the-badge" alt="Win32 API" /> <img src="https://img.shields.io/badge/SFML-1a1b26?style=for-the-badge&logo=sfml&logoColor=9ece6a" alt="SFML" /> <img src="https://img.shields.io/badge/CMake-1a1b26?style=for-the-badge&logo=cmake&logoColor=2dd4bf" alt="CMake" /> <img src="https://img.shields.io/badge/CLion-1a1b26?style=for-the-badge&logo=clion&logoColor=bb9af7" alt="CLion" /></td></tr>
</table>

## 🧭 Journey

```text
2023 ─┬─ started programming in C++
      ├─ algorithms, strings, files, linked lists, OOP
      └─ first GUI app: a password manager on pure WinAPI
2026 ─┬─ modern C++20 + CMake
      ├─ switched to Arch Linux + Hyprland
      └─ wrote ~9k lines of Rust to make that desktop my own
next ─── your team? let's talk 👇
```

## 📬 Contact

- ✈️ Telegram: [@devolods](https://t.me/devolods)
- ✉️ Email: [volodymyrshaposhnikov1@gmail.com](mailto:volodymyrshaposhnikov1@gmail.com)
- 💼 LinkedIn: [Volodymyr Shaposhnikov](https://www.linkedin.com/in/volodymyr-shaposhnikov-7898a9396/)

<sub>My early C++ coursework (about two dozen small exercises) is archived privately. Happy to share it on request.</sub>

<div align="center">

<img src="./assets/divider.svg" width="100%" alt="" />

<sub>made on Arch, btw · Tokyo Night × teal</sub>

</div>
