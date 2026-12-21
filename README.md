> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# KayaBot 🤖

> [🇬🇧 English](README.en.md) | 🇮🇷 فارسی

A bot that monitors [kaya.ir](https://kaya.ir) and submits proposals automatically.

Using Selenium and headless Chrome, the bot signs in to your account, checks the list of newly published projects, and automatically submits proposals for eligible ones.

---

## ✨ Features

- **Cookie-based login**: login cookies are saved once and reused for up to 30 days (SQLite database).
- **Automatic monitoring**: refreshes the projects page every few minutes and detects new projects.
- **Country filter**: projects registered from the specified countries are ignored.
- **Smart pricing**: reads the price range (e.g. `250 - 300`) and enters its **average** into the proposal's price field.
- **Automatic proposal**: fills in the price, delivery time, and description text, then clicks the submit button.
- **Duplicate project detection**: projects you've already submitted a proposal for are not opened again.
- **Stealth mode**: scripts to make the browser less detectable as a bot.
- **Full logging**: events are recorded both in the console and in the `kaya_monitor.log` file.

---

## 📁 Project structure

```
kayabot/
├── main.py            # main bot code (authentication, monitoring, proposal submission)
├── descriptions.txt   # the proposal text sent for every project
├── requirements.txt   # required dependencies
├── README.md          # this file (Persian)
└── README.en.md       # English version
```

Files generated during runtime (ignored by git):

| File | Description |
|------|-------------|
| `kaya.db` | SQLite database for storing cookies |
| `kaya_monitor.log` | bot log file |
| `chromedriver.log` | Chrome driver log |
| `*.png` | debug screenshots on errors |

---

## ⚙️ Prerequisites

- Python 3.8 or higher
- Google Chrome browser

---

## 🚀 Installation

```bash
git clone https://github.com/p-a-x-e-m/KayaBot.git
cd KayaBot
pip install -r requirements.txt
```

If you need to install Chrome manually:

```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install ./google-chrome-stable_current_amd64.deb
```

---

## 🔧 Configuration

### 1. Login credentials

Account credentials are read from **environment variables**, so your password never ends up in the code. The cookie encryption key must also be generated separately:

```bash
# generate encryption key (once)
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Linux / macOS:

```bash
export KAYA_USERNAME="your_username"   # phone number or email for the account
export KAYA_PASSWORD="your_password"
export KAYA_COOKIE_KEY="<key generated above>"
```

Windows (PowerShell):

```powershell
$env:KAYA_USERNAME = "your_username"
$env:KAYA_PASSWORD = "your_password"
$env:KAYA_COOKIE_KEY = "<key generated above>"
```

> ℹ️ If these variables aren't set, the bot stops with a clear error.
> Session cookies are encrypted with `KAYA_COOKIE_KEY`, and `kaya.db` is written to disk only in encrypted form.
> If you change the key, the previous cookies can't be read and the bot performs a fresh login.

### Optional variables

| Variable | Default | Description |
|----------|---------|-------------|
| `KAYA_DEBUG` | `false` | Run the browser with a visible window (for troubleshooting) |
| `KAYA_DEBUG_ARTIFACTS` | `false` | Save screenshots of authenticated pages on error |
| `KAYA_CHECK_INTERVAL` | `5` | Interval between project checks, in minutes |
| `KAYA_LOG_LEVEL` | `INFO` | Log level (`DEBUG` for more detail) |
| `KAYA_NO_SANDBOX` | `false` | Disable the Chrome sandbox — only inside a container running as root |
> ⚠️ اسکرین‌شات‌های دیباگ ممکن است اطلاعات حساب شما را نشان دهند؛ فقط در صورت نیاز موقت آن را روشن کنید.

### ۲. آدرس پروژه‌ها

```python
self.target_url = "https://kaya.ir/projects/jobs/17"
```

### ۳. کشورهای حذف‌شده

```python
self.excluded_countries = ['India', 'Pakistan', 'Bangladesh']
```

### ۴. متن پروپوزال

متن پیشنهادی خود را در فایل [`descriptions.txt`](descriptions.txt) بنویسید.
(نسخه پیش‌فرض شامل معرفی، تخفیف ۲۰٪ ویژه پروژه اول، و دعوت به گفتگوست.)

### ۵. بازه زمانی بررسی

در انتهای `main.py`:

```python
monitor.monitor_new_projects(check_interval=5)  # هر ۵ دقیقه یک‌بار
```

---

## ▶️ اجرا

```bash
python main.py
```

خروجی نمونه:

```
Starting Kaya.ir Project Monitor
Monitoring URL: https://kaya.ir/projects/jobs/17
Excluded countries: ['India', 'Pakistan', 'Bangladesh']
Press Ctrl+C to stop
```

برای توقف ربات کافی است `Ctrl+C` را بزنید؛ درایور مرورگر به‌صورت تمیز بسته می‌شود.

---

## 🧠 نحوه کار

```
┌─────────────────────────┐
│   احراز هویت (کوکی یا    │
│     ورود دستی)          │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│  بازخوانی صفحه پروژه‌ها   │◄──── هر check_interval دقیقه
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│ استخراج عنوان، قیمت،     │
│ کشور، زمان انتشار +      │
│ فیلتر کشور و زمان        │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│ حذف پروژه‌های تکراری      │
└───────────┬─────────────┘
            ▼
┌─────────────────────────┐
│ باز کردن پروپوزال، پر    │
│ کردن قیمت/زمان/متن و     │
│ ارسال                     │
└─────────────────────────┘
```

---

## 📌 نکات

- **اولین اجرا**: مرورگر باز می‌شود و باید ورود را انجام دهید تا کوکی‌ها ذخیره شوند.
- زمان ارسال به‌صورت **دقیقه‌ای** روی همان روز تفسیر می‌شود؛ اگر ساعت پروژه از زمان فعلی جلوتر باشد، یک روز قبل در نظر گرفته می‌شود.
- اگر کوکی‌ها منقضی شوند، ربات به‌صورت خودکار به ورود دستی برمی‌گردد.
- ربات در حالت `debug=True` اجرا می‌شود؛ برای اجرای بدون پنجره آن را `False` کنید.

---

## ⚖️ مسئولیت

استفاده از این ابزار بر عهده خودتان است. از رعایت قوانین سایت مربوطه و
استفاده منصفانه از ربات اطمینان حاصل کنید.

---

## 📄 لایسنس

MIT


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
