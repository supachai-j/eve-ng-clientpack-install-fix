# EVE-NG ClientPack 3.0 (macOS) — วิธีแก้ปัญหาติดตั้งไม่ได้

คู่มือสำหรับผู้ที่ดาวน์โหลด `EVE-ClientPackV3.dmg` จาก EVE-NG แล้วติดตั้งบน macOS ไม่ได้

> repo นี้**ไม่ได้แจกไฟล์ติดตั้ง** — ดาวน์โหลดได้จากลิงก์ทางการของ EVE-NG เท่านั้น

## อาการที่พบ

- ดับเบิลคลิก `.dmg` หรือ `.pkg` แล้วขึ้นข้อความทำนองว่า *"cannot be opened because the developer cannot be verified"* หรือ *"Apple could not verify ... is free of malware"*
- หรือติดตั้งเสร็จแต่ `Eve Client.app` / `telnet` ไม่ทำงาน

## สาเหตุ (ที่ตรวจแล้ว)

ตรวจไฟล์เวอร์ชันที่ดาวน์โหลดเมื่อ 2026-12-07 (ขนาด 103,277,056 bytes, SHA-256 `9c3e4127c8a666b0ad91fda56b1370bceddbbfad55e25b8f2b813deb03346cfc`):

- ไฟล์ `.dmg` ไม่มี code signature (`spctl`: *no usable signature*)
- ข้างในคือ `EVE-NG ClientPack 3.0.pkg` ซึ่ง**ไม่มี signature เช่นกัน** (`pkgutil --check-signature`: *no signature*)
- macOS Gatekeeper จึงบล็อกไฟล์ที่มี quarantine flag (ไฟล์ที่โหลดด้วยเบราว์เซอร์จะมี flag นี้)
- `hdiutil verify` ผ่าน แปลว่า **ไฟล์ไม่เสียหาย** แต่ไม่ได้ยืนยันว่าเป็นของแท้จาก EVE-NG — ตรวจ SHA-256 กับค่าที่ EVE-NG ประกาศไว้ก่อนใช้งานเสมอ

## ขั้นตอนแก้ไข

### วิธีที่ 1: อนุญาตผ่าน System Settings (แนะนำ)

1. ดับเบิลคลิก `.dmg` (หรือ `.pkg`) ให้ขึ้นข้อความบล็อกหนึ่งครั้ง
2. เปิด **System Settings → Privacy & Security**
3. เลื่อนลงไปที่หัวข้อความปลอดภัย แล้วกด **Open Anyway** (เปิดอีกครั้งแล้วยืนยันด้วยรหัสผ่านเครื่อง)
4. ทำตามตัวติดตั้งจนเสร็จ

### วิธีที่ 2: ใช้ Terminal (ถ้าวิธีที่ 1 ไม่มีปุ่ม)

```bash
# 1) ตรวจ hash ของไฟล์ที่โหลดมา เทียบกับค่าที่ EVE-NG ประกาศ
shasum -a 256 ~/Downloads/EVE-ClientPackV3.dmg

# 2) mount แบบ read-only
hdiutil attach -readonly -nobrowse ~/Downloads/EVE-ClientPackV3.dmg

# 3) ติดตั้งด้วย installer ของ macOS (ต้องใส่รหัสผ่านเครื่อง)
sudo installer -pkg "/Volumes/<ชื่อ volume>/EVE-NG ClientPack 3.0.pkg" -target /

# 4) eject เมื่อเสร็จ
hdiutil detach "/Volumes/<ชื่อ volume>"
```

> ขั้นตอนนี้เป็นการข้าม Gatekeeper สำหรับแพ็กเกจที่ไม่ได้ signed ควรทำเฉพาะกับไฟล์จากแหล่งที่คุณเชื่อถือ (ลิงก์ทางการของ EVE-NG)

## หลังติดตั้ง: สิ่งที่ postinstall script เปลี่ยนในเครื่อง

- เปลี่ยน default app ของ URL scheme `telnet` เป็น **iTerm** (ถ้ามีในเครื่อง)
- เปลี่ยน default app ของ URL scheme `vnc` และ `capture` เป็น **Eve Client**
- ติดตั้ง `/usr/local/bin/telnet` และ `/Applications/Eve Client.app`
- คัดลอก preference ของ iTerm (`com.googlecode.iterm2.plist`) ถ้ายังไม่มีไฟล์นี้ในเครื่อง

ถ้าไม่ต้องการ ให้เปลี่ยนค่ากลับผ่าน Finder → Get Info → Open with / หรือเลือก "Change All"

## ทดสอบ

```bash
ls -d "/Applications/Eve Client.app" && echo "Eve Client: OK"
/usr/local/bin/telnet --help >/dev/null 2>&1; echo "telnet exit=$?"
```

## ถอนการติดตั้ง

ไม่มี uninstaller ที่ให้มา ลบด้วยตนเอง:

```bash
sudo rm -rf "/Applications/Eve Client.app"
sudo rm -f /usr/local/bin/telnet
```

## หมายเหตุ

- คู่มือนี้ทดสอบบน macOS 26.4 (Apple Silicon, arm64)
- ไม่ใช่เอกสารทางการของ EVE-NG — หากมีปัญหาเกี่ยวกับตัวโปรแกรมเอง ติดต่อ EVE-NG โดยตรง
- ยินดีรับ issue / PR หากพบอาการหรือเวอร์ชันอื่นที่ต่างออกไป
