# Lynx Launcher

**Minecraft Java Launcher** — รันเชอร์ขนาดเล็ก สไตล์เรียบง่าย ขาว-ดำ
สร้างด้วย Rust + Tauri และ UI เป็น **React / JSX (Vite)**

**Powered by Lynx Hack**

![Lynx Launcher](preview/home.png)

## แนวคิด UI

- ธีมขาว-ดำ minimal editorial วางคอลัมน์กลางแบบเว็บพอร์ตโฟลิโอ
- เส้นไกด์และเส้นคั่นแบบ dashed, ตัวอักษรเล็ก, พื้นที่ว่างเยอะ
- ไอคอนจาก Lucide (SVG) ทั้งหมด — ไม่มี emoji
- หน้าต่างขนาดเล็ก **900 × 640** (ย่อ/ขยายได้)

## คุณสมบัติ

- **เลือกเวอร์ชัน Minecraft Java** — Release / Snapshot / ย้อนหลัง พร้อมช่องค้นหา
- **ดาวน์โหลดเฉพาะเวอร์ชันที่เลือก** — client, libraries, natives และ assets ตรวจ SHA-1 เฉพาะไฟล์ที่ต้องใช้
- **Java Runtime อัตโนมัติ** — ตรวจหา Java ที่มี หรือดาวน์โหลด Temurin JRE/JDK ที่ตรงกับเวอร์ชันเกม
- **Mod loader** — Vanilla, Fabric และ Forge
- **OptiFine** — ดาวน์โหลดและติดตั้งให้อัตโนมัติเมื่อเลือก Forge + OptiFine (ผ่าน BMCLAPI mirror)
- **Mods folder** — เปิดโฟลเดอร์มอด หรือเพิ่มไฟล์ `.jar` เข้าเกมได้จากรันเชอร์
- **Microsoft Login** — Device Code Flow → Xbox Live → XSTS → Minecraft Services พร้อมต่ออายุ token และเปิดหน้า Microsoft อัตโนมัติ
- **โหมดออฟไลน์** — สำหรับเซิร์ฟเวอร์ที่ปิด online-mode
- **Settings** — RAM, Java path, โฟลเดอร์เกม, ความละเอียด, Fullscreen, ปิดรันเชอร์เมื่อเข้าเกม, จำนวนไฟล์ดาวน์โหลดพร้อมกัน, JVM args
- **คลิกเดียวจบ** — ติดตั้งและเปิดเกมจากปุ่มเดียว

## Microsoft Login — ไม่ต้องใช้ Azure

ค่าเริ่มต้น Lynx ใช้ **shared public client ID** จากโครงการ [mcauth3](https://github.com/GongSunFangYun/mcauth3) (MIT)
เพื่อให้กด **Sign in with Microsoft** แล้วเข้าสู่ระบบได้เลย โดยไม่ต้องสร้าง Azure App เอง

- กด **Sign in with Microsoft** → เบราว์เซอร์เปิดหน้า Microsoft อัตโนมัติ
- กรอกรหัสที่แสดงในหน้าต่าง Lynx
- ถ้าเบราว์เซอร์ไม่เปิดเอง ให้กด **Open Microsoft**

### ใช้ Client ID ของตัวเอง (ทางเลือก)

ถ้าต้องการแอปของตัวเอง แอปของ mcauth3 เป็นเพียงค่าเริ่มต้น:

1. ไปที่ [Azure Portal → App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)
2. สร้างแอปใหม่ เลือก **Personal Microsoft accounts**
3. ไปที่ **Authentication → Advanced settings → Allow public client flows = Yes**
4. ส่งคำขออนุญาตใช้ Minecraft API ที่ [aka.ms/mce-reviewappid](https://aka.ms/mce-reviewappid)
5. ใส่ **Application (client) ID** ในหน้า Settings → Advanced

> Shared client ID อาจถูก rate limit หรือถูกปิดได้ในอนาคต หากต้องการความเสถียรระยะยาวแนะนำให้ใช้ Client ID ของตัวเอง
> แอป Azure ที่ยังไม่ได้รับอนุมัติ Minecraft API จะถูกปฏิเสธเมื่อเรียก Minecraft Services (HTTP 403)

ข้อมูลบัญชีถูกเก็บแบบ plaintext ใน `%APPDATA%\LynxLauncher\account.json` บนเครื่องของคุณเท่านั้น
ไม่มีการส่งข้อมูลออกไปยังเซิร์ฟเวอร์ของ Lynx Hack

## ไฟล์ที่พร้อมใช้งาน

- `dist\LynxLauncher-Setup-1.0.0.exe` — installer (per-user, ไม่ต้องสิทธิ์ admin)
- `dist\LynxLauncher-Portable-1.0.0.zip` — portable (ต้องมี `WebView2Loader.dll` อยู่ข้าง exe)
- `dist\LynxLauncher-Source-1.0.0.zip` — ซอร์สโค้ด

installer จะติดตั้ง WebView2 Runtime ให้ถ้ายังไม่มี และสร้าง shortcut บน Desktop / Start Menu
ไฟล์ installer ไม่ได้ code-sign จึงอาจขึ้นคำเตือน SmartScreen — เลือก **More info → Run anyway**

## ที่เก็บข้อมูล

| ข้อมูล | ตำแหน่ง |
|---|---|
| การตั้งค่า / บัญชี / log | `%APPDATA%\LynxLauncher` |
| เกม / เวอร์ชัน / โลก | `%APPDATA%\.lynx` (เปลี่ยนได้ใน Settings) |
| Mods | `%APPDATA%\.lynx\mods` |
| Mods ที่ปิด OptiFine ไว้ | `%APPDATA%\.lynx\mods-disabled` |
| Java runtime ที่ดาวน์โหลด | `%APPDATA%\LynxLauncher\runtime` |

การถอนการติดตั้งจะ **ไม่ลบ** โลกและไฟล์เกมของคุณ

## Build

ต้องมี:

- Rust (target `x86_64-pc-windows-gnu`) และ MinGW-w64 (gcc, windres)
- Node.js 20+ และ npm
- WebView2 Runtime (มีใน Windows 10/11 โดยทั่วไป)
- NSIS 3.13+ สำหรับสร้าง installer

```powershell
cd ui
npm install
npm run build
cd ..

cargo build --release
```

หรือใช้สคริปต์เดียว:

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

ไฟล์ที่ได้: `target\release\lynx-launcher.exe` และ `dist\LynxLauncher-Setup-1.0.0.exe`

`WebView2Loader.dll` ต้องอยู่ข้าง `lynx-launcher.exe` เสมอ (ตัว installer จัดการให้แล้ว)

## โครงสร้างโปรเจกต์

```
src/               Rust backend (Tauri)
  main.rs          commands + window setup
  config.rs        settings / account persistence
  minecraft.rs     manifest, downloader, launcher
  auth.rs          Microsoft device code flow
  java.rs          Java detection / Temurin download
  loaders.rs       Fabric / Forge / OptiFine integration
ui/                React / JSX frontend
  src/App.jsx      application UI
  src/styles.css   white editorial theme
  index.html       Vite entry
installer/         NSIS script + assets
icons/             app icon
preview/           screenshots
```

## Mod loader / OptiFine

- **Fabric** ติดตั้งจาก Fabric Meta และใช้ mods มาตรฐานของ Fabric
- **Forge** ใช้ official Forge installer แบบ headless; ครั้งแรกอาจใช้เวลาหลายนาที และซ่อนหน้าต่าง console ไว้
- **OptiFine** รองรับร่วมกับ Forge เท่านั้น (Vanilla/Fabric จะปิดตัวเลือกนี้)
  ตัวรันเชอร์ดาวน์โหลด OptiFine จาก BMCLAPI mirror และวางไว้ใน `mods/` ให้
- การปิด OptiFine จะย้ายไฟล์ไป `mods-disabled/` แทนการลบ

## หมายเหตุ

- Lynx Launcher ไม่ได้มีส่วนเกี่ยวข้องกับ Mojang Studios หรือ Microsoft
- Minecraft และ Minecraft Java Edition เป็นเครื่องหมายการค้าของ Mojang Studios
- โลโก้ที่ใช้เป็นงานที่ผู้ใช้จัดหาให้

© 2026 Lynx Hack
