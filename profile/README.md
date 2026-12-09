<div align="center">

# XcyCloneV3

**A fast, modern Telegram MTProto stack for Python and Rust.**

Talk to the whole Telegram API from user accounts or bots, always on the latest layer.

![Telegram API Layer](https://img.shields.io/badge/Telegram_API-Layer_234-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-1.100+-DEA584?style=flat-square&logo=rust&logoColor=white)
![License](https://img.shields.io/badge/License-LGPL--3.0-blue?style=flat-square)

</div>

---

## Projects

### 🦀 [pyrorust](https://github.com/xcyclonev3/pyrorust)
Async MTProto client library for Rust, built on tokio. Pure Rust with no `unsafe` code. It keeps the familiar pyrofork API (same methods, types, filters and handlers), reads pyrofork session files, and runs thousands of accounts in one process.

```toml
[dependencies]
pyrorust = { git = "https://github.com/xcyclonev3/pyrorust" }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

### 🐍 [pyrofork](https://github.com/xcyclonev3/pyrofork)
Elegant, fully asynchronous MTProto framework for Python. It covers every raw function of Layer 234 plus Bot API 10.5 features as high-level, type-hinted methods.

```bash
pip install -U "git+https://github.com/xcyclonev3/pyrofork.git"
```

### ⚡ [tgcrypto-pyrofork](https://github.com/xcyclonev3/tgcrypto-pyrofork)
Portable C extension for MTProto encryption: AES-256 in IGE, CTR and CBC modes, accelerated with AES-NI on x86-64 and Crypto Extensions on ARM64. pyrofork picks it up automatically.

```bash
pip install -U "tgcrypto-pyrofork @ git+https://github.com/xcyclonev3/tgcrypto-pyrofork.git"
```

---

## Why XcyCloneV3

| | |
|---|---|
| **Latest layer** | Tracks new Telegram API layers quickly. Layer 234 and Bot API 10.5 are already supported. |
| **Two languages, one API** | Write in Python today and move hot paths to Rust later without relearning the API. |
| **Hardware-accelerated crypto** | AES-NI and ARM64 Crypto Extensions keep encryption off the critical path. |
| **Built for scale** | Designed for running many accounts and bots in a single process. |

---

## Credits

pyrofork and tgcrypto-pyrofork build on the work of the [Pyrogram](https://github.com/pyrogram/pyrogram) and [TgCrypto](https://github.com/pyrogram/tgcrypto) authors and their contributors. Original copyright notices are kept in the source files. All projects are released under the **GNU LGPL-3.0**.
