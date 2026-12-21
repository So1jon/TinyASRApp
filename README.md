# TinyASRApp

**TinyASRApp** — macOS uchun ishlab chiqilgan yengil va tezkor **Menu Bar** diktovka ilovasi. U **TinyASR** dvigateli va **Silero VAD** yordamida ovozni oflayn rejimda matnga aylantiradi hamda **Microsoft Word** va boshqa ilovalarga **real-time** tarzda avtomatik kiritadi.

---

## Asosiy imkoniyatlar

- **Real-time diktovka:** Yozishni to‘xtatmasdan, tasdiqlangan matn bo‘laklarini (`committed`) navbat bilan faol oynaga kiritib boradi.
- **Native `CGEvent` injection:** `AppleScript` / `System Events` cheklovlarini chetlab o‘tib, to‘g‘ridan-to‘g‘ri macOS `CGEvent` (`Cmd + V`) orqali tezkor matn joylash.
- **Paste Queue tizimi:** `pasteQueue` va `alreadyPastedLength` mexanizmi yordamida so‘zlar bir-birining ustiga tushib ketishi va takrorlanishining oldini oladi.
- **Global Hotkey (`Fn + F6`):** Istalgan ilova ichida Carbon API orqali ovoz yozishni boshlash va to‘xtatish.
- **Oflayn modellar:** `uz.tzf` (o‘zbek tili), `silero_vad.onnx` (ovozni aniqlash) va `tinypar.tpar` modellarini bevosita ilova bundle’i ichidan ishlatadi.
- **Menu Bar rejimi:** `LSUIElement` orqali Dock’ni band qilmasdan faqat tepa panelda ishlash imkoniyati.

---

## Loyiha tuzilishi

```text
TinyASRApp/
├── TinyASRApp/
│   ├── TinyASRAppApp.swift          # Menu Bar va ilova kirish nuqtasi
│   ├── DictationController.swift    # Hotkey, ASR, pasteQueue va CGEvent boshqaruvi
│   ├── AudioRecorder.swift          # Mikrofondan audio olish
│   ├── TinyASREngine.swift          # TinyASR + Silero VAD wrapper
│   ├── Info.plist                   # LSUIElement, CFBundleIconFile va ruxsatlar
│   ├── AppIcon.icns                 # Ilova ikonkasi
│   ├── uz.tzf                       # O‘zbek tili modeli (~39 MB)
│   ├── silero_vad.onnx              # Silero VAD modeli (~2.2 MB)
│   └── tinypar.tpar                 # Qo‘shimcha parametrlar fayli
├── deploy.sh                        # Avtomatik yig‘ish va /Applications ga o‘rnatish skripti
└── TinyASRApp.xcodeproj
```

---

## Talablar

- **macOS** (Apple Silicon yoki Intel / Hackintosh)
- **Xcode** (loyihani yig‘ish uchun)
- **Majburiy ruxsatlar:**
  - `Accessibility` — `CGEvent` orqali `Cmd + V` tugmasini yuborish uchun.
  - `Microphone` — ovoz yozish uchun.

---


```

### Birinchi marta ishga tushirishda ruxsat berish

1. **System Settings → Privacy & Security → Accessibility** bo‘limiga kiring.
2. Agar ro‘yxatda eski `TinyASRApp` bo‘lsa, uni **`-`** tugmasi bilan o‘chirib tashlang.
3. **`+`** tugmasini bosib, **`/Applications/TinyASRApp.app`** ni tanlang va kalitini **ON** holatiga o‘tkazing.
4. **Microphone** bo‘limida ham `TinyASRApp` yoqilganligini tekshiring.

---

## Foydalanish

1. Microsoft Word (yoki istalgan matn muharriri) oynasini oching va kursor qo‘ying.
2. **`Fn + F6`** tugmalarini bosing — ovoz yozish boshlanadi.
3. Gapirayotgan paytingizda tasdiqlangan matn bo‘laklari real-time tarzda kursoringiz turgan joyga tushib boradi.
4. **`Fn + F6`** tugmalarini qayta bosing — qolgan oxirgi so‘zlar kiritilib, sessiya yakunlanadi.

---

## Muammolarni hal qilish (Troubleshooting)

### Matn Clipboard’ga tushyapti, lekin Word’ga avtomatik yozilmayapti
- Ilova `codesign --force --deep --sign -` bilan qayta imzolanganda macOS eski **Accessibility** ruxsatini bekor qiladi.
- **Yechim:** `System Settings → Privacy & Security → Accessibility` bo‘limida `TinyASRApp` ni **`-`** bilan olib tashlab, `/Applications/TinyASRApp.app` ni **`+`** bilan qaytadan qo‘shing.

### Binary ichida yangi `CGEvent` kodi borligini tekshirish
```bash
strings /Applications/TinyASRApp.app/Contents/MacOS/TinyASRApp | grep -E "AXIsProcessTrusted|sendCommandV"
```

### Terminal orqali debug loglarni ko‘rish
```bash
killall TinyASRApp 2>/dev/null
/Applications/TinyASRApp.app/Contents/MacOS/TinyASRApp
```

---

