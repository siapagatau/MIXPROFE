# MIXJOS (mix.jos.android.lwbdgt) — v1.21 (kode 21)

APK **DTX** yang pad-nya diganti kontrol **mixer**: mic → reverb / echo / EQ → speaker, EQ audio global, efek untuk suara app lain, panel floating, dan YouTube in-app.
Tampilan, palet, tema, background, visual sentuhan, pemilih skin, dan Skin Engine berasal dari DTX; yang diganti hanya isinya.

Dokumen ini menggambarkan kondisi KODE SAAT INI. Riwayat per versi ada di `CHECKPOINT.md` (arsip; fitur yang sudah dihapus ditandai di bagian "Sudah dihapus" di sana).

## Layar utama
- Sakelar kiri-kanan di atas: **MIXER | YOUTUBE** (`ModeSwitch.kt`).
- **MIXER** = satu halaman yang digulir (`MixAllPage.kt`). Urutan atas ke bawah: PANGGUNG (bila nyala) → **CHANNEL** → **MIKROFON** (skin mixer bila skin aktif, selain itu panel klasik) → **DINAMIKA MIC** → **EQUALIZER AUDIO** → **KOMPRESOR** → **EQUALIZER 31 BAND** → **FX**. Tidak ada "mode" atau tab yang harus dinyalakan dulu.
- **YOUTUBE** = browser YouTube layar penuh. Setelan ada di jendela **MIXJOS** yang naik dari bawah (isinya `MixAllPage` yang sama; TEMA / SKIN / RESET ada di kepala jendela). Tutup dengan tarik ke bawah, ketuk area gelap, atau tombol Kembali.
- Strip bawah: **FLOATING · PANGGUNG · TEMA · SKIN** + tombol ikon reset audio. Tab tipis di tepi kanan menyembunyikan / menampilkan strip.
- Panel **FLOATING** memakai panel yang sama (`MixerGrid`) dan ikut skin yang aktif; yang tidak tampil di floating hanya bagian yang butuh mode YouTube in-app.

## Panel klasik (tanpa skin) — `MixerPanel.kt`
Layar utama dan floating memanggil `MixerGrid` yang sama; data kartu dari `MixGroups` (`MainActivity.kt`). Tiap kartu punya saklar ON/OFF (ketuk seluruh baris judul). Knob diputar mengelilingi pusat (searah jarum jam = naik); ketuk dua kali = nilai awal.
Susunan LEBAR dipakai bila lebar ≥ 720 dp dan lebar ≥ 1,3 × tinggi; selain itu TEGAK (3 knob per baris, digulir).
- **MIKROFON**: MIC (VOLUME, GATE), REVERB (WET, DRY, WIDTH, DAMP, ROOM, CESS), ECHO (DELAY, FEEDBACK, MIX), EQ MIC (LOW, MID, HIGH), kartu LEVEL (meter mic).
  Lebar: `[MIC 2][REVERB 6]` / `[ECHO 3][EQ MIC 3][LEVEL 2]`. Tegak: `[MIC 2][LEVEL 1]` / `[REVERB 3+3]` / `[ECHO 3]` / `[EQ MIC 3]`.
- **DINAMIKA MIC**: hanya kartu **DUCKING** (DEPTH, THRESH, RELEASE), tanpa indikator / meter.
- **EQUALIZER AUDIO**: GAIN, SUB, LOW, MID, HIGH + meter OUT (EQ untuk suara semua app, bukan mic).
Warna: indikator (busur knob, meter, LED saklar) hijau tetap `IndicatorGreen`; warna TEMA dipakai di pita judul, judul kartu, dan teks tombol.

## Jalur mic (native, `cpp/KaraokeEngine.cpp`)
Urutan per sampel, semua IIR / perkalian (tidak menambah latensi):
hum → LOWCUT (VOKAL PRO) → HISS (STUDIO MIC) → gate → LEVELER (VOKAL PRO) → *pendeteksi ducking* → kompresor mic → DE-ESS → fader Mic Volume → EQ MIC → NGUK + DENSITY (VOKAL PRO) → BODY / MUD / PRES / AIR → EXCITE → LIMIT (STUDIO MIC) → KERAS + SILK (VOKAL PRO) → reverb ‖ echo (paralel) → softClip.
- **STUDIO MIC** (`MicStudio.kt`, `cpp/MicStudio.h`, kunci `mstudio.*`) dan **VOKAL PRO** (`MicPro.kt`, `cpp/MicPro.h`, kunci `mpro.*`): default ON, nilai bawaan = preset PREMIUM. **Tidak ada kartu / tombolnya di layar** (hanya bisa dipakai lewat skin yang menyebut function-nya). Nilai awalnya diisi `MicPresets` (`MicPro.kt`).
- **Kompresor mic** (`micomp.*`, `MicFx.kt`, `cpp/MicDynamics.h`): default OFF dan tidak ada kartu di layar; hanya bisa dinyalakan lewat skin yang memakai function-nya.
- **DUCKING**: lihat bagian bawah.

## DUCKING
Saat mic bicara, musik diredam; saat mic diam naik pelan. Default OFF.
- Mesin native `MicDucker` (`cpp/MicDynamics.h`) membaca mic SESUDAH gate dan menghitung peredaman (dB ≤ 0) dengan attack, hold 250 ms, dan release yang diatur. DEPTH 0..-24 dB, THRESH -60..-10 dB, RELEASE 100..2000 ms.
- `Ducker.kt` membaca peredaman itu ±30× per detik (dibulatkan 0,5 dB) lalu menerapkannya: ke **YouTube in-app** lewat volume pemutar (`ChUi.ytGain`), dan ke **audio app lain** lewat gain masuk efek global (`GlobalEqEngine.setDuckDb`; efek global dijaga hidup selama ducking ON dan mic menyala). Volume MASTER dan jalur mic tidak disentuh.
- **Tanpa indikator**: tidak ada meter peredaman di kartu DUCKING maupun di strip channel DUCKING, dan loop meter 33 ms tidak lagi memanggil native untuk peredaman. Nama `meter.duck` / `meter.comp` masih ada di katalog skin supaya skin lama tetap valid, tetapi nilainya selalu 0.

## MIXER CHANNEL
Bagian **CHANNEL** (di atas MIKROFON): deretan strip seperti mixer sungguhan. Tiap strip punya fader vertikal, meter, dan tombol ON. Bawaan hanya **MASTER**; tile **TAMBAH** menawarkan: **MIC, YOUTUBE, EQ AUDIO, REVERB, DELAY, KOMPRESOR, EQ KANAN, EQ KIRI, DUCKING**, serta band **parametrik** (`ChPeq.kt`). Tombol **x** di judul strip menghapus channel; urutan diubah dengan tekan-lama lalu geser. Strip hanya papan kontrol untuk fungsi yang sudah ada, jadi nilainya sinkron dengan panel klasik, skin, dan floating. Kode: `ChannelMixer.kt`.
- YOUTUBE, REVERB, DELAY hanya berfungsi di mode YouTube in-app (di floating tidak tampil, pilihannya pudar).
- Meter channel: segmen yang membaca level suara sungguhan; REVERB dan DELAY mengikuti level pemutar YouTube. Channel OFF = tidak ada segmen menyala. Strip DUCKING tidak punya meter.

## REVERB + DELAY otomatis (YouTube in-app)
Tidak ada kartu setelan REVERB AUDIO; hanya channel **REVERB** dan **DELAY** (tombol ON + fader level, mandiri). DELAY dibuat tipis seperti "dobel" (jeda ±88 ms). Jalur yang OFF diputus di halaman. Kode: `SysReverbEngine.kt` (setelan), `YtReverb.kt`, `YtScripts.kt` (Web Audio).
Efek suara YouTube in-app (EQ, kompresor, FX, reverb, delay, ducking) berjalan di halaman web (Web Audio); tidak ada rekam layar / MediaProjection.

## Efek audio global (suara semua app)
EQ AUDIO, EQUALIZER 31 BAND, KOMPRESOR, dan FX memakai efek yang sama: `DynamicsProcessing` di audio session 0 (`GlobalEqEngine.kt`, dijaga hidup oleh `GlobalEqService`). Di mode YouTube in-app, efek yang sama dijalankan di halaman (Web Audio), bukan di session 0.
- **EQUALIZER 31 BAND**: L dan R masing-masing 31 fader (20 Hz–20 kHz, ±12 dB) + GAIN; ketuk dua kali = 0 dB. Skin bertipe `eq`.
- **KOMPRESOR**: Attack, Release, Rasio, Frekuensi, Threshold, Gain + Keseimbangan L/R + Volume + Setel ulang. Skin bertipe `comp`.
- **FX** (`TaFx.kt`, `TaFxPanel.kt`): **BERSIH SOUND**, **FX RACK** (SUBSONIC, SUB BASS, TUBE DRIVE, 8D PAN), **PARAMETRIC** (0..16 band bebas, tipe filter, Frekuensi / Gain / Q, kanal L+R / L / R, Preamp).
- **BERSIH SOUND**: filter EQ statis (bukan kompresor) yang dilipat ke pre-EQ 31 band. Memotong dulu: SUB (Buang, Rapat), LOW (Wung 150 Hz, Butek 330 Hz, Kotak 500 Hz, Nguk 1 kHz), HIGH (Kasar 2 kHz, Capek 3,5 kHz, Desis 7,5 kHz, Halus rak turun di atas ±12 kHz). Lalu **TAMBAL** (menaikkan): PADAT bukit 70 Hz sampai +6 dB, HANGAT bukit 220 Hz sampai +5 dB, KILAU rak ±10 kHz sampai +5 dB. Karena ada yang naik, gain masuk diturunkan sebagian (`Fx.cleanHeadroomDb`, faktor 0,7 × boost terbesar). 4 preset: BERSIH, LEMBUT, JERNIH, MALAM; teks status "PRESET: <nama>" / "KUSTOM" / "OFF". Angka frekuensi dan batas naik adalah pilihan desain, belum diuji dengar atau diukur.

## Skin
Skin Engine DTX + 3 tambahan: `toggle`, `slider`, lampu `meter`. Katalog function dan aturan lengkap: `PROMPT_SKIN_MIXER.md` (juga `PROMPT_SKIN_EQUALIZER.md`, `PROMPT_SKIN_KOMPRESOR.md`). Function di luar katalog (`FunctionRegistry.kt`) membuat skin ditolak oleh `SkinValidator`.
Tidak ada skin bawaan di APK: semua diunduh dari satu repo, `https://github.com/siapagatau/ALL-TYPE-SKIN-MIXJOS` (branch master); `index.json` punya field `type` per skin (`mixer` | `comp` | `eq` | `stage`), dan tiap tab pemilih skin hanya menampilkan tipenya. `assets/config/*-repo.json` menunjuk index yang sama.
Saat skin mixer aktif, **DINAMIKA MIC** (DUCKING) tampil sebagai bagian klasik tepat di bawah skin.
Zoom floating (skin aktif): cubit dua jari, atau tombol - / 1x / + (1x–4x).

## PANGGUNG (live stage)
Tombol **PANGGUNG** menampilkan panggung di atas mixer (skin bertipe `stage`). Scene mengikuti jam HP atau dikunci manual; layar green screen bisa berisi foto, GIF, atau video (tanpa suara). Mode EDIT: lampu sorot dan lampu biasa. Kode: `StagePanel.kt`, `StageModel.kt`, `StageMedia.kt`. Di floating hanya tampil, tidak bisa diedit.

## YOUTUBE in-app
Browser YouTube layar penuh (`MixjosBrowser.kt`, `YoutubeWeb.kt`, `YtScripts.kt`), notifikasi media di latar (`YtPlaybackService.kt`). Login disimpan (cookie WebView di-flush ke disk).

## Struktur kode (package `com.kendang.realpads`)
- `MainActivity.kt` (activity, `MixerScreen`, strip bawah, daftar `MixGroups`), `MixAllPage.kt`, `MixerPanel.kt`, `MixerTiles.kt`, `ModeSwitch.kt`, `MixjosBrowser.kt`.
- `ChannelMixer.kt`, `ChPeq.kt` — MIXER CHANNEL.
- `MicFx.kt`, `Ducker.kt`, `MicStudio.kt`, `MicPro.kt` + `AudioEngine.kt` + `cpp/` (Oboe `KaraokeEngine`, `MicDynamics.h`, `MicStudio.h`, `MicPro.h`, `SysReverb.*`) — jalur mic.
- `GlobalEqEngine.kt`, `GlobalEqService.kt`, `Eq31.kt`, `Compressor.kt`, `TaFx.kt`, `YtFx.kt`, `YtReverb.kt`, `SysReverbEngine.kt` — efek audio.
- `SettingsStore.kt` / `SettingsBus.kt` — setelan mic; `FloatingBody.kt`, `FloatingWindowService.kt`, `FloatingZoom.kt` — floating.
- `skin/` — Skin Engine + `MixerBridge` (satu-satunya penghubung skin / UI → engine; nilai berkunci NAMA FUNCTION) + `FunctionRegistry` (katalog resmi).
Menambah kontrol baru: tambah function di `FunctionRegistry` + `MixerBridge.values` / `pushValue`, lalu daftarkan di `MixGroups`; bila perlu tempat khusus, atur di `MixerPanel.kt`.

## Build
GitHub Actions → **Build Debug APK** (JDK 17, SDK 36, NDK 28.2.13676358, CMake 3.22.1, Gradle 9.3.1). Artefak `apk-mixjos-debug`; bila gagal unduh `build-reports`. minSdk 26, compileSdk / targetSdk 36.
Uji DSP mandiri di PC: `g++ -O2 -std=c++17 tools/test_micstudio.cpp -o t && ./t`. Ikon: `python3 tools/make_icon.py` (Pillow).

## Status verifikasi (jujur)
- Kode BELUM dikompilasi dan BELUM dijalankan di perangkat dalam sesi terakhir (sandbox tanpa Android SDK); hanya diperiksa statis (kurung seimbang, simbol yang dihapus tidak lagi dipakai). Kirim log Actions bila ada error kompilasi.
- Dokumen ini ditulis ulang pada v1.21d dengan mencocokkan: susunan layar, urutan jalur mic, default setelan, katalog channel, katalog function skin, dan konfigurasi build. Bagian PANGGUNG, YOUTUBE, zoom floating, dan detail repo skin dipertahankan dari catatan versi lama dan TIDAK dicek ulang baris per baris.
- Angka-angka DSP (BERSIH SOUND / TAMBAL, STUDIO MIC, VOKAL PRO) adalah pilihan desain; hanya sebagian DSP mic yang diuji di PC dengan sinyal buatan, belum ada uji dengar di perangkat.
