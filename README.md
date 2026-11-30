# 🌙 Niramish Panjika — Lunar Veg-Day Calendar

A single-file, offline web calendar that tells you **which days are veg days and which are non-veg days**. It follows the Hindu lunar calendar (tithi, paksha, lunar month) and Indian festivals.

Every tithi is **calculated from the actual positions of the Sun and Moon** for your location's sunrise, so the calendar works for any past, present or future year (1600–2500), with no internet, server or external data.

---

## ✨ Features

### Veg-day rules (each one can be switched on/off)
- **Tithis:** Ekadashi, Purnima, Amavasya, Chaturdashi, Ashtami (both pakshas), Trayodashi / Pradosh (optional)
- **Lunar months:** Sawan (Shravana) and Kartik, including Adhik Maas years
- **Shukla Paksha of Kartik**
- **Sankranti** (start of each solar month), optional
- **Weekly veg days:** choose any weekday, e.g. Thursday or Saturday
- **Festivals:** 82 festivals across India, each one can be counted as a veg day or not
- **Manual override:** mark any single day as veg or non-veg (e.g. a family puja or a guest visit)

### Calendar
- **Month view:** veg/non-veg colour, moon phase, tithi, Purnima/Amavasya badges and festival names
- **Year view:** all 12 months at a glance, with veg/non-veg counts per month
- **Veg / Non-Veg / Festival-day counts** for the selected month or year
- **Today card:** today's status, next veg day and next non-veg day
- **Day details:** tithi at sunrise, tithi end time, skipped (kshaya) tithi, paksha, Purnimanta and Amanta month, moon illumination, sunrise and sunset

### Festivals
- Covers Hindu, regional, Sikh, Jain, Buddhist, Christian, Islamic and national festivals
- Searchable list with **All / Upcoming / Veg only** filters
- Settings list shows **dates for the selected year**, sorts **by date or by name**, and has **All on / All off** buttons
- Collapsible panels

### Other
- **Location setting** (Kolkata, Barrackpore, Delhi, Mumbai, Chennai, Bengaluru, Patna, Varanasi or custom lat/long), used for sunrise-based tithi
- **Purnimanta** (North India) or **Amanta** month system
- **Udaya tithi** (tithi at sunrise, traditional) or **Strict** mode (counts any tithi that touches the day)
- **⬇ .ics export:** import the year's veg days into Outlook or Google Calendar
- **🖨 Print-friendly** month and year views
- **Responsive:** works on phone, tablet and desktop
- **Settings are saved automatically** in your browser

---

## 🚀 Usage

### Open locally
Download `index.html` and open it in any modern browser (Chrome, Edge, Firefox or Safari). Nothing to install.

### Host on GitHub Pages
1. Create a new repository (e.g. `niramish-panjika`).
2. Upload `index.html` and `README.md`.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
5. After a minute or two the site will be live at:
   `https://<your-username>.github.io/niramish-panjika/`

---

## 💾 How settings are saved

Your rules, location, festival choices, weekly veg days and manual marks are saved automatically in the browser's **localStorage**. When you open the page again they are still there.

Things to know:
- Settings are stored **per browser and per device**. They do not sync between your phone and laptop.
- Opening the file locally and opening it from GitHub Pages count as **two different sites**, each with its own settings.
- Private/Incognito windows and clearing site data will reset them.
- **Reset to defaults** in the settings panel restores the original rules.

No data ever leaves your device.

---

## 🔭 How it works

| Part | Method |
|---|---|
| Sun position | Meeus solar algorithm with nutation |
| Moon position | Meeus lunar theory (main periodic terms) |
| Time correction | ΔT polynomial (Espenak & Meeus) |
| Sidereal zodiac | Lahiri ayanamsa |
| Tithi | Moon–Sun elongation ÷ 12° |
| Lunar month | Amavasya-to-Amavasya, named by the Sun's sidereal sign; Adhik Maas detected automatically |
| Sunrise / sunset | Solar declination and equation of time for your coordinates |
| Festival day | Tithi at the traditional time of day (sunrise, midday, afternoon, pradosh or midnight) |
| Christian / Islamic | Easter computus; tabular Hijri calendar |

---

## ⚠️ Accuracy notes
- Most accurate between roughly **1700 and 2300**.
- When a tithi changes very close to sunrise, regional panchangs may differ by **one day**.
- Islamic festival dates are **approximate (±1 day)** because they depend on actual moon sighting.
- Regional customs vary. Use the toggles and manual marks to match your family's practice.

---

## 📁 Files

| File | Description |
|---|---|
| `index.html` | The complete app (HTML, CSS and JavaScript in one file) |
| `README.md` | This file |
