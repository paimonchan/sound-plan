# AI Sound Plan — Knowledge Base

Knowledge base untuk riset & tracking project AI suara. Berisi dokumentasi model, benchmark, deployment guide, dan panduan deployment.

---

## Quick Start

### Project Inventory
See `INVENTORY.md` for complete list of installed tools, models, scripts, and paths.

### Local Apps
**YuE2** (music generation) terinstall di `E:\AI\audio.cpp\` — Q8 GGUF via audio.cpp (C++/ggml, tanpa Python), jalan di RTX 5070 12 GB (peak ~5.8 GiB). Detail: `plan/yue2-install-q8.md`.

### YuE2 Templates (ComfyUI)

Tersimpan di **`E:\AI\eikei-plan\custom\workflows\music\`** (source) dan **`E:\AI\ComfyUI\user\default\workflows\music\`** (aktif di menu Workflows). Jaga keduanya tetap sinkron.

Struktur folder: `music/` (root — song satu-off), **`music/bgm/`** (semua BGM instrumental), `music/hype-anison/` (12 hype anison OP), `music/2010s-anime/` (8 arketipe 2010-an), `music/electro-pop/` (12 electro-pop).

| Template | Lokasi | Isi |
|----------|--------|-----|
| `yue2_int8_text_to_song.json` | root | Dasar text-to-song 48 kHz, checkpoint INT8 `yue2_3b_int8_convrot.safetensors`, jalur ABC (`cot=full`). |
| `yue2_anison_jrock.json` | root | Anison/J-rock (BPM 152, D major, gitar distorsi, vokal female). |
| `yue2_anison_jrock_v2.json` | root | Varian J-rock (BPM 168, E minor, twin guitar, double-kick). |
| `yue2_anison_jpop.json` | root | Anison J-pop/electro (BPM 183, D minor verse → E♭ minor chorus +1 semitone, supersaw trance synth). |
| `yue2_anison_jrock_instrumental.json` | root | Versi instrumental (best-effort). |
| **`music/bgm/`** | — | — |
| `yue2_bgm_epic_battle.json` | `bgm/` | BGM battle dark-fantasy instrumental (violin/strings + female choir lead), `max_duration` = durasi klip (mis. 45.28). |
| `yue2_bgm_forest_duel.json` | `bgm/` | BGM duel hutan (pedang vs tombak), taiko + shakuhachi + strings. 51s via **skor ABC suplai sendiri** (34 bar @160 BPM, voice Vocal = rests), blok negasi 6 tag. |
| `yue2_bgm_pose_30s.json` | `bgm/` | BGM 30s upbeat kawaii electro-pop (BPM 144, bright synth + punchy bass) mengikuti profil referensi "Pose! Pose! Pose! seedance2.5". |
| `yue2_bgm_ink_dance.json` | `bgm/` | BGM wuxia ink dance (guzheng/erhu/dizi + taiko), 30s via skor ABC suplai sendiri (12 bar @96 BPM). |
| `yue2_bgm_akachan_lightchan_01.json` | `bgm/` | BGM battle akachan (api) vs lightchan (petir), taiko/brass/strings, 60s (4×15s klip chain). |
| `yue2_cha_sirin_pat_01.json` | `bgm/` | BGM kid-friendly happy (ukulele/glockenspiel/toy piano), BPM 120 C major. **Pakai instrumental LoRA** (lihat di bawah). |
| `yue2_cha_sirin_pat_02.json` | `bgm/` | Varian motif baru (F–G–C–Am7), ritme sama seperti pat_01. Pakai instrumental LoRA. |
| `yue2_bgm_fantasy_orchestral_01.json` | `bgm/` | BGM orchestral fantasy ("genshin-like"), BPM 100 C major, 16 bar = 38.4s. Pakai instrumental LoRA. |
| `yue2_bgm_akachan_lightchan_02.json` | `bgm/` | BGM battle akachan (api) vs lightchan (petir) 30s / varian 45s; **beat-forward** (BPM 168–184 terukur). Belum pakai LoRA (tag-only). |
| `yue2_bgm_akachan_lightchan_03.json` | `bgm/` | BGM battle lane **03**, **45s** @150 BPM D minor (varian 42). Arc: intro→build→chorus→**bridge nyaris senyap** (S6 heartbeat silence)→finale (aksen terkuat clash #3 ~26.5s)→outro soft. Tag-only, abc kosong, tanpa LoRA. |
| `yue2_bgm_akachan_lightchan_03_fun.json` | `bgm/` | **Varian FUN**: electro swing / bouncy big band, **45.0s @144 BPM D minor**, 27 bar **skor tangan** → aksen tepat (lunge 3.3s, crate 11.7s, **senyap 20–25s**, riser 25s, **SLAM 26.67s**, soft resolve 45s). Tema sneaky `a-a-Bb-a-g-f`. |
| `yue2_bgm_akachan_lightchan_03_fun_anime.json` | `bgm/` | **FUN ala ANIME + suara cewek saja**: 45.00s @156 BPM, tag-only (durasi penuh; skor tangan versi fun berhenti di 30–37s). Female choir/girls choir/soprano + `no male vocals/voice/choir`. Ganti arah dari electro-swing. |
| `yue2_bgm_akachan_lightchan_03_video34.json` | `bgm/` | **BGM khusus `rtx_hb_00004_.mp4`** (34.209s, cut 18/20.5/24.5/30.5/32.5, visual peak 22.5–25s). **34.2s** @154 BPM, tag-only. Funky anime action, `loose syncopated groove` (tidak kaku), suara cewek saja. |
| `yue2_bgm_akachan_lightchan_03_video34_inst.json` | `bgm/` | **INSTRUMENTAL MURNI** (tanpa nyanyi/choir) untuk video yang sama: **34.286s** 22 bar @154 (skor tangan) + **LoRA instrumental ON** (abc terisi, link dilepas, cot=full) + 9 negasi vokal. Aksen: bar13 break, bar15 & bar21 HIT. |
| `bgm/akachan_03_fun_jp/yue2_bgm_akachan_03_fun_jp.json` | `bgm/` | **FUN + rasa JEPANG**: royal road IV–V–iii–vi (`G-A-F#m-Bm`) **D major** @154. Skor **44 bar (2 pass) = 68.57s** + `max_duration` 68.6 → **trim 34.29s**. LoRA ON (0% vokal). Aksen bar15 & bar21. seed 8401. |
| `bgm/sirin_daily_02/yue2_bgm_sirin_daily_02_game.json` | `bgm/` | **Daily 02 (Laundry Day) nuansa GAME**: loop `C-G-Am-F`, chiptune arpeggio + marimba/celesta, **110 BPM C major**, 16 bar = **34.909s** (video 34.917s). Skor 2 pass (32 bar/69.82s) + `max_duration` 69.8 → **trim 34.909s**. LoRA ON. seed 8501. |
| `bgm/sirin_daily_03/yue2_bgm_sirin_daily_03_game.json` | `bgm/` | **Daily 03 (main game handheld) — GAME versi DEWASA 18–34, v3 TAG-ONLY + hook nagih**: `[chorus]` 3×, `catchy hypnotic four-note hook`, `BPM 110 E minor`, `max_duration` **34.92** → output == 34.92s (pas video 34.917s). Tanpa chiptune dominan/toy piano. LoRA di-bypass. seed 8701. |
| `bgm/abel_young_01/yue2_bgm_abel_young_01_comedy_battle.json` | `bgm/` | **Comedy battle slapstick** untuk `Abel Young 01` (34.917s): pizzicato sneaky + brass blats + tuba + xylo/woodblock + timpani, **152 BPM D minor**, `[chorus]`×3. TAG-ONLY, `max_duration` 34.92, LoRA bypass, seed 8801. |
| `bgm/abel_young_02/yue2_bgm_abel_young_02_comedy_sneeze.json` | `bgm/` | **Comedy battle + timing bersin** untuk `Abel Young 02` (34.917s): `staccato double stabs` + `sudden comedic stops` + `[break]` jeda komedi, **156 BPM D minor**. TAG-ONLY, `max_duration` 34.92, LoRA bypass, seed 8901. |
| `bgm/sirin_daily_04/yue2_bgm_sirin_daily_04_unboxing.json` | `bgm/` | **Daily 04 v3 CATCHY/NAGIH (dewasa)**: indie-funk, motif **4 nada + rest** `a' z a' c'' a' z e'' z` dipindah tiap akor (`Am–F–C–G`), ulang 8×; **118 BPM A minor**, 15 bar = **30.51s** (video 30.667s). Skor 2 pass + `max_duration` 61.0 → trim 30.51s. LoRA ON, seed 9401. |
| `bgm/sirin_general/yue2_bgm_sirin_general_catchy.json` | `bgm/` | **Template SERBAGUNA Sirin v2, ANTI-"anak TK"**: melodi register **MID** (`d'–f'–a`), **D minor `Dm–Bb–F–C`**, motif 4 nada + rest ×8, **110 BPM**, 16 bar = **34.909s**; skor 2 pass + `max_duration` 69.8 → trim 30/34.9/60. LoRA ON, seed 9601. |
| `bgm/sirin_daily_05/yue2_bgm_sirin_daily_05_robot.json` | `bgm/` | **Daily 05 (robot vacuum) v3 HOOK 2 DETIK**: minimal electro-funk, **110 BPM B minor `Bm–G–D–A`**, **bar 1 = 6 nada** (motif selesai 1.64s) + bar 2 ulang, BUMP bar 8 & 12, 16 bar = **34.909s**. Skor 2 pass + `max_duration` 69.8 → trim. LoRA ON, seed 9901. |
| `bgm/sirin_morning_15s/yue2_bgm_sirin_morning_orchestra_15s.json` | `bgm/` | **Catchy ORCHESTRA 15s** untuk video 9:16 (`relayvsr_x4_00008_.mp4`, 15.083s): **128 BPM D major** → 8 bar = **15.00s**; hook 4 nada naik `D–A–Bm–G`, bar 1 tanpa intro; string ostinato + brass + woodwinds + harp + timpani. Skor 24 bar (45s) + `max_duration` 45 → trim 15.0. LoRA ON, seed 10001. |
| `bgm/sirin_medieval_15s/yue2_bgm_sirin_medieval_15s.json` | `bgm/` | **MEDIEVAL/bardic 15s** (video sama): **128 BPM D DORIAN**, lute + vielle + hurdy-gurdy + pipe + tabor, motif 4 nada naik, 8 bar = **15.00s**. Skor 24 bar + `max_duration` 45 → trim 15.0. LoRA ON, seed 10101. |
| `bgm/sirin_medieval_15s/yue2_bgm_sirin_medieval_var2_15s.json` | `bgm/` | **MEDIEVAL VAR 2**: **A DORIAN**, **144 BPM** → **9 bar = 15.000s**; tema naik-lalu-turun, gittern + shawm + hand drum, chord Am/Dm/G. Skor 27 bar + `max_duration` 45 → trim. LoRA ON, seed 10201. |
| `bgm/sirin_medieval_15s/yue2_bgm_sirin_medieval_var3_15s.json` | `bgm/` | **MEDIEVAL VAR 3 (TikTok catchy)**: **159 BPM D Dorian**, **10 bar = 15.094s**; melodi **oktaf atas** (`a''-c'''`), **drone dibuang**, hook 4 nada ×6/pass, tabor strong downbeat. Skor 30 bar + `max_duration` 45.3 → trim 15.083. LoRA ON, seed 10301. |
| `bgm/sirin_daily_07/yue2_bgm_sirin_hoodie_day_35s.json` | `bgm/` | **Daily 07 "Hoodie Day"** — tema BARU cozy bedroom pop: **F major `Dm–Bb–F–C`**, **124 BPM**, 18 bar = **34.839s** (video 34.917s). Hook 4 nada selesai 1.94s, loop bar 18→1, register `a'–e''`. Skor 54 bar + `max_duration` 104.5 → trim 34.84. LoRA ON, seed 15001. |
| `bgm/miya_long_walk_01/yue2_bgm_miya_long_walk_01_30s.json` | `bgm/` | **Miya "Golden Hour"**: catchy indie pop, **D major `D–A–Bm–G`**, **110 BPM**, 14 bar = **30.545s** (video 30.667s). Satu cell sinkopasi 11×/14 bar, nilai 2/4/6/8 (bukan lagu anak). Skor 56 bar + `max_duration` 122 → trim. LoRA ON, seed 18001. |
| `bgm/miya_long_walk_01/yue2_bgm_miya_long_walk_01_texture_30s.json` | `bgm/` | **Miya v2 + TEXTURE**: lapisan nada oktaf atas (bar 6–9) + build bertahap (polos → bertekstur → penuh → lift), cell catchy tetap 9×. 110 BPM D major, 14 bar = **30.545s**. LoRA ON, seed 19001. |
| `bgm/miya_long_walk_01/yue2_bgm_miya_walk_hype_30s.json` | `bgm/` | **Miya "HYPE" (dari nol)**: **0 bar diawali rest**, 6 nada/bar, kontur NAIK `a'→c''→e''→g''`, **133 BPM** A minor `Am–F–C–G`, 17 bar = **30.677s**. PEAK chorus bar 9–12. LoRA ON, seed 20001. |
| `bgm/miya_long_walk_01/yue2_bgm_miya_walk_jedag_30s.json` | `bgm/` | **Miya "JEDAG-JEDUG" (palet instrumen BARU)**: jersey club triplet kick + 808 + amapiano log drum + bed squeak + cowbell; melodi **stab** (6 nada + 1 jeda/bar), **0 bar diawali rest**, **140 BPM** A minor `Am–F–C–G–Dm`, 2 pass = **30.857s**. LoRA ON, seed 21001. |
| `bgm/miya_long_walk_01/yue2_bgm_miya_jedag_v2_30s.json` | `bgm/` | **Miya "JEDAG-JEDUG v2" CRAFT BARU TOTAL**: **F# minor pentatonik**, kontur **LOMPATAN** (kuart/kuint/oktaf), loop **9 bar ganjil**, **kendang koplo + 808 + log drum + gamelan metal + cowbell**, ritme `2-2-4-2-4-2`. **141 BPM**, 18 bar = **30.638s**. LoRA ON, seed 22001. |
| `bgm/export03_boss/yue2_bgm_export03_boss_52s.json` | `bgm/` | **Boss battle (dari nol)**: hybrid orchestral + **hard taiko** + distorted bass drop + low string ostinato + industrial hits, **148 BPM D minor**, 32 bar = **51.89s**. Struktur dipetakan ke cut video: DROP bar 12–19 (golem 18.8s), FINALE bar 28–31 (meteor 44.5s), HIT bar 32. LoRA ON, seed 23001. |
| `bgm/export03_ritual/yue2_bgm_export03_ritual_52s.json` | `bgm/` | **Boss "RITUAL" (graph manual)**: **D phrygian dominant**, **tressillo 3+3+2**, ostinato oktaf, tanpa simbol akor, 125 BPM, 27 bar = **51.84s**; DROP bar 10–18 (golem), FINALE 23–26 (meteor). LoRA bypass, seed 24001. |
| `bgm/export03_hype/yue2_bgm_export03_hype_52s.json` | `bgm/` | **Boss "HYPE" (graph manual)**: **D double harmonic** (2× augmented second), motif **dipalu on-beat** 7×/32 bar, stutter + HIT ganda, palette club+orchestral, tanpa simbol akor. **148 BPM**, 32 bar = **51.892s**; DROP bar 10–20, FINALE 25–30. LoRA bypass, seed 25001. |
| `bgm/export03_hype/yue2_bgm_export03_hype_cont_47s.json` | `bgm/` | **PART 2 hype — KONTI, KLONING PERSIS part 1**: style IDENTIK 520 char (BPM 148), link abc tetap ke planner (link 9), hanya `max_duration` 46.92 + seed 25002 + prefix. Pelajaran: skor ABC diabaikan kalau link abc ke planner; `part2_47s`/`part2b_47s` DIHAPUS (2026-11-29). |
| `bgm/export03_in/yue2_bgm_export03_in_52s.json` | `bgm/` | **Boss "IN" — nada JEPANG asli**: **tangga In/miyako-bushi `D Eb G A Bb`**, **struktur JO–HA–KYU** (kepadatan 1.8→3.4→7.2 nada/bar), instrumen koto+shakuhachi+biwa+taiko+hyoshigi, tanpa simbol akor. **130 BPM**, 28 bar = **51.692s**; golem → HA, meteor → KYU. LoRA bypass, seed 26001. |
| `bgm/ohayo_01/yue2_bgm_ohayo_01_morning_12s.json` | `bgm/` | **A Ohayo Trial 01 — "Ohayo Bounce" (CATCHY TIKTOK, dari nol)**: **A major** (`a b ^c d e ^f ^g`), **166 BPM**, 8 bar = 11.566s, tanpa simbol akor (K:C + aksen eksplisit); hook stutter 2 bar identik `a' a' b' ^c'' a' _ e'' ^c'' a' _` (selesai 1.45s); bar 6 tangga naik 8th, bar 7 stutter 16th -> **DROP di beat 3 = 9.398s** (= CUT video 9.417s, beda 19ms) -> `e''4 ^c''2 e''2`; bar 8 tag `e'' _ e'' ^c'' e'' a'` (tonik). 3 pass = 24 bar (34.70s) + `max_duration` 34.72 → **trim 11.542s**. Graph manual dari nol (12 node/17 link). LoRA ON, seed 34001. |
| `yue2_cha_sirin_citypop_funk_60s.json` | `bgm/` | **Instrumental energik**: city pop / future funk, 128 BPM, A minor, 32 bar = 60s. Hook `a'-c''-e''-g''` naik lalu turun; break di bar 11 & 26, lift brass di 12 & 27. Slap bass, gitar clean chorus, brass stabs, sax. **Bukan lo-fi**. Inilah arah yang dipilih user (2026-10-20). |
| `bgm/demon_slayer_02/yue2_bgm_demon_slayer_02_12s.json` | `bgm/` | **Demon Slayer-style battle 02 — "Wisteria Blade" (REBUILD STERIL, dari nol)**: **C# minor** (`^c ^d e ^f ^g a b`), **176 BPM**, 10 bar x 2 pass = 20 bar (bar 1.3636s, 27.273s), tanpa simbol akor, graph baru 10 node/13 link (id 1-10), KSampler **euler/simple 28 step**, LM temp 0.95/top_p 0.9/top_k 80/rep 1.15, style ditulis ulang (0 token sama dgn template lama). Motif gallop `^c'' ^d'' ^c'' ^g' ^c''`; cut 9.375 = akhir bar 7 (^c'' tonik), hit akhir bar 9 = 10.909s; `max_duration` 27.28 → **trim 11.875s**. LoRA ON, seed 36001. `demon_slayer_01` DIHAPUS. |

### BGM YuE2 — aturan "per-project builder" (sejak 2026-12-20)

- **Satu project = satu script** `custom/scripts/build_bgm_<project>.py` yang **self-contained**: semua nilai (style, ABC, tempo, tangga, sampling LM, KSampler, seed, prefix, Note) ditulis langsung di file itu; **tidak impor / baca / kloning** template atau script project lain (tidak ada "preset bersama").
- Project baru: salin script sebagai template kosong, lalu **WAJIB tulis ulang semua nilai dari nol**.
- Script wajib: validasi skor (16 unit/bar; nada di luar tangga = gagal), tulis ke 2 lokasi (repo + deploy), cek sha256 mirror, dan audit vs semua template lama (`style token sama = 0`, `n-gram nada 4/6 sama = 0`).
- Yang tetap sama antar project hanya engine YuE2 (`yue2_3b_int8_convrot` + LoRA `ar_lora_inst_v3abc_comfyui`, abc terisi + link abc dilepas, `mode=full`) dan format input ABC (`V: Vocal` rest + `V: Ins`).
- Contoh penerapan BGM: `custom/scripts/build_bgm_demon_slayer_02.py` → `bgm/demon_slayer_02/yue2_bgm_demon_slayer_02_12s.json`.
- **Lagu vokal juga per-project**: `custom/scripts/build_song_akari_no_michi.py` → `song/akari_no_michi/yue2_song_akari_no_michi.json`. Engine lagu vokal = YuE2-RS tanpa LoRA + link `abc` ke planner (`GenerateABC → PreviewAny → GenerateMusic`, `mode=full`, `max_duration` = cap/ending natural). Audit wajib: `style token sama = 0` + `baris/4-gram lirik sama = 0` vs semua template musik lama.

### Lagu vokal (bukan BGM)

| Template | Lokasi | Catatan |
|---|---|---|
| `yue2_song_anison_rs_60s.json` | `music/song/` | **Lagu vokal anison di YuE2-RS**. Ckpt `yue2_3b_RS-TW-2.0x0.75_int8_convrot` (3.69 GB, terpasang 2026-11-15), **tanpa LoRA**, `abc` kosong + **link abc ke planner** (23→14→22), `mode=full`, `max_duration 60`. Lirik orisinal romaji, `[female vocal]`. seed 11001; prefix `audio/song_anison_01`. README di `music/song/`. |
| `akari_no_michi/yue2_song_akari_no_michi.json` | `music/song/` | **LAGU VOKAL "AKARI NO MICHI" (灯の道)** — gaya insert-song anime emosional, acuan gaya `C:\Users\Paimon\Downloads\AUDIO ME.m4a` (= audio track *Kamado Tanjiro no Uta*, Demon Slayer OST; 274.06s, **76 BPM**, **D minor**, female vocal + piano -> strings -> band/orkestra). **Hanya gaya yang diacu; lirik 63 baris romaji 100% orisinal**. Engine **YuE2-RS** (`yue2_3b_RS-TW-2.0x0.75_int8_convrot`, tanpa LoRA), `abc` widget kosong + **link abc ke planner** (`GenerateABC -> PreviewAny -> GenerateMusic`, `mode=full`), `max_duration` **360** (cap; ending natural, target ~4:00–4:40). Graph baru 11 node/16 link (id 1–11); planner ABC seed 37002 (max 10000, temp 0.72 / top_p 0.92 / top_k 36 / rep 1.008 / window 128); Music LM seed 37001 (temp 1.02 / top_p 0.94 / top_k 90 / rep 1.25); KSampler 30 step euler/simple. Style 453 char, **0 token sama** + **0 baris/4-gram lirik sama** vs 95 template lama. Builder `custom/scripts/build_song_akari_no_michi.py`; prefix `audio/song_akari_no_michi`. **Sudah dirender user** → `output/audio/song_akari_no_michi_00001.flac` (247.2s, 4:07). Potongan **battle 30s**: `output/audio/song_akari_no_michi_00001_battle_30s.wav` (final chorus 189.45–219.45s, drop band 190.53s, fade-out 1.1s, -14.2 LUFS / TP -3.5) + `_orig.flac`. |

> **YuE2-RS (Ruach Studio)** = fine-tune penuh dari YuE2-3B (FW 32.6k track → TW 109k track / ~6.6k jam). Kelebihan: skor lebih sehat (320 plan diuji 0 rusak), stray tones 4.33 → 1.6–2.2, noise floor lebih rendah, ada kamus tag (FW/TW-VOCABULARY). Kekurangan: **lirik kurang jelas** (Whisper error 20.0% → 23–26%), treble lebih rendah, **LoRA yang dilatih di base tidak kompatibel**, lisensi CC-BY-NC-SA-4.0. Decoder baru `YuE2-VAE-RS x3` (belum dipasang).

### ACE Music v1 Flash (engine baru, 2026-12-23)

- **Terpasang**: `E:\AI\ComfyUI\models\checkpoints\ace_music_v1_flash_int8_convrot.safetensors` (**6.92 GB / 6.44 GiB**, SHA256 `488199ccb20e60b094a89b4f0a1e3a1d490a474e82eafe81ccb7c8baaa7fa71f`); ComfyUI **v0.49.3** (nodes `AceMusicFlash*` + template resmi sudah ada). Lisensi **ACE Music v1 Flash Community License** (komersial boleh; >USD 500k/tahun wajib lapor; layanan generate untuk orang lain perlu lisensi terpisah). Sumber: `Comfy-Org/ACE-Music-V1-Flash`.
- **Template A/B**: `music/ace_music/akari_no_michi/ace_music_akari_no_michi.json` (+ mirror `E:\AI\ComfyUI\user\default\workflows\music\ace_music\akari_no_michi\`, README di folder repo) — versi ACE Flash dari lagu orisinal kita **"Akari no Michi"** (lirik 63 baris aksara Jepang, caption natural language 1399 char, cap `duration` 274.04 s, SeedNode 38001 + KSampler seed 38002, KSampler 15 step `ab3`/`simple`, plan_mode ABC `generate` + Music `use supplied plan` via link plan+abc, output FLAC prefix `audio/ace_music_akari_no_michi`). Builder per-project: `custom/scripts/build_ace_akari_no_michi.py`.
- **Aturan ACE**: caption = deskripsi SUARA (bukan lirik, sebut bahasa `Japanese`); lyrics pakai tag `[Verse 1]`/`[Chorus]`/`[Instrumental]` dst; caption+lyrics **≤ 4096 char** (2136/4096); lyrics kosong = instrumental. **Tidak ada negative prompt / LoRA** di nodes ComfyUI. Durasi asli = output `seconds` node Generate Music (`duration` hanya cap, max 600 s). **Jangan Ctrl+B** node Generate ABC (bypass mengirim caption ke input plan → error). Reference audio/timbre cover/repaint/stems/voice clone hanya di app standalone `acemusic`.
- **vs YuE2 kita** (ringkas): Flash unggul **kecepatan** (± 15 s compute per 31 s audio; 3:40 ≈ 55 s di RTX 5090), **durasi 10 menit**, **30 bahasa** (termasuk Jepang, Indonesia, Melayu), prompt adherence (WildSongBench Q3O 4.791 vs 4.682; SongBench 6.582 vs 6.494) dan **lisensi komersial**; YuE2 kita unggul **kontrol BGM presisi** (ABC manual + LoRA instrumental 0% vokal + `max_duration` deterministik), **kualitas audio/decoder lebih bersih** (komunitas: Flash punya hiss halus; hybrid populer: Flash nulis skor ABC → YuE2 yang render/nyanyi), PER dengan skor lebih rendah (0.0830 vs 0.0949). Belum ganti YuE2; ACE dipakai untuk A/B lagu vokal/lagu panjang.


- **Template baru (2026-12-23)**: `music/ace_music/stahl_und_stern/ace_music_stahl_und_stern.json` (+ mirror `E:\AI\ComfyUI\user\default\workflows\music\ace_music\stahl_und_stern\`, README di folder repo) — lagu orisinal baru **"STAHL UND STERN" (鋼と星)** gaya anime battle/ending hybrid orchestral-rock-electronic. Acuan gaya: `C:\Users\Paimon\Downloads\Sawano Hiroyuki - aLIEz Aldnoah.Zero Full Lyrics.m4a` (268.77 s, **99 BPM**, **E minor**, female vocal median F#4, drum+bass hampir konstan, chorus -9.5 dB, bass drop-out verse 21–29 s, form: verse cepat → chorus besar → break orkestra/choir → bridge German/English → breakdown drum tipis → final chorus → outro). **Caption** natural-language 1846 char; **lirik 68 baris ORISINAL** Jepang + English + German (hook `Raise the steel, Stahl und Stern...`; total 3264/4096 char); cap `duration` **268.84 s**; SeedNode **39001** (plan+ABC+token) / KSampler **39002** (waveform); catatan dedicated di workflow = node 13 MarkdownNote 3376 char (profil ref, form, isi, audit 0 baris/JP4/LA4/caption-8word, builder); graph 13 node / 21 link; planner ABC `generate` + Music `use supplied plan`; output FLAC prefix `audio/ace_music_stahl_und_stern`. Builder per-project `custom/scripts/build_ace_stahl_und_stern.py` (validasi + audit 0 baris + 0 char-4gram Jepang + 0 word-4gram Latin vs 122 template lama; sha256 mirror `e1f02b37…`). Belum dirender.


- **Template FRESH (2026-12-23):** `music/ace_music/donnerkrone/ace_music_donnerkrone.json` (+ mirror `E:\AI\ComfyUI\user\default\workflows\music\ace_music\donnerkrone\`, README di folder repo) — project BARU **"DONNERKRONE" (雷冠)**, disusun **fresh dari nol** mengikuti **dokumentasi resmi ACE Music v1 Flash** (`docs/PROMPTING.md` + `docs/API.md` + template resmi ComfyUI `audio_ace_music_flash.json`) — bukan dari doc/template project lama. Acuan gaya: `Sawano Hiroyuki - aLIEz Aldnoah.Zero Full Lyrics.m4a` (268.77 s, **99 BPM**, **E minor**, female vocal median F#4, hybrid orchestral rock+electronic, chorus -9.5 dB, bass drop-out verse 21–29 s). **Caption 600 char** (anjuran docs ~30–600 char; E minor, 99 BPM, 4/4, powerful female lead, rapid JP verses, EN/DE hooks, choir; hybrid drums/synth bass/staccato strings/brass/piano; form lengkap); **lirik 69 baris orisinal** dengan **tag section + catatan aransemen setelah dash** (`[Chorus - Full Band, Powerful Female Lead, Layered Harmonies, Orchestra, Choir]`, `[Bridge - Rhythmic German and English Half-Spoken Vocal, Stomping Drums, Brass]`, dll) + backing vocal dalam kurung `(hey! hey!)`/`(oh-oh-oh)`; total **2931/4096 char**. Graph BARU **13 node / 21 link (id 101–113; link 201–221; layout baru)**; `MarkdownNote` node 113 = catatan dedicated project + audit; cap `duration` **268.80 s**; SeedNode **40001** (plan+ABC+token) / KSampler **40002** (waveform) 15 step `ab3`/`simple`; planner ABC `generate` + Music `use supplied plan` (plan+abc ter-link); output FLAC prefix `audio/ace_music_donnerkrone`. Builder per-project `custom/scripts/build_ace_donnerkrone.py` (audit 0 baris / 0 char-4gram Jepang / 0 word-4gram Latin / 0 caption-8word vs 191 text block template lama; sha256 mirror `9fce7197…`). Belum dirender.


> **Eksperimen daily-life yang sudah DIHAPUS** — 2026-10-18: `daily_01` 90s/60s/120s (jazzy/lounge → "musik kafe"), `pastoral`, `lofi`, `musicbox`, `bright`, `acoustic`. **2026-10-20**: semua `lazy_day*` (asli, var2, soft, catchy, catchy2, indie), `videofit_60s*`, dan `lazy_song_60s` (lagu vokal) + 44 file render-nya. Yang dipertahankan: **`citypop_funk_60s`** saja.
>
> **Pelajaran nada**: untuk klip cozy/daily-life, hindari (a) harmoni jazz maj7/7 → terdengar seperti musik kafe, (b) melodi yang terus mengalir tanpa jeda. Yang cocok = **melodi sparse (banyak rest) + akor diatonik sederhana**, dan jangan "kekanak-kanakan" (tanpa kawaii chibi/ukulele/glockenspiel).
>
> **Catchy (earworm)** = motif pendek (5–6 nada) **diulang identik** di beberapa akor (cell yang sama atas C→G→Am→F), ritme sinkopasi + 1 rest sebagai "napas" (call & response), lalu di-*recall* di section berikutnya — bukan melodi panjang yang terus berubah.
>
> **DURASI (koreksi 2026-10-23, dicek langsung di kode)** — **bukan node, bukan token budget**: `CONTEXT = 24576` dan prompt kita hanya ~1.5k token, jadi `max_tokens = max_duration × 25` terpenuhi. Yang terjadi: **model berhenti sendiri** (mengeluarkan `MUSIC_END`) di ~500–590 frame (20–24s ≈ 15 bar), tepat di bar aksen pertama karena pola "hit lalu rest" terbaca sebagai **kadens akhir**. Bukti: setelah `max_duration` dinaikkan 34.2 → 45, output tetap 19.7–23.7s; sedangkan **tag-only** (abc kosong, planner) keluar **34.20 / 45.00 tepat**. **Aturan:** (a) durasi harus tepat → **tag-only**; (b) kalau wajib skor/LoRA → terima output ~60–70% lalu sambung/loop di post, atau pakai tag-only + Demucs untuk vokal; (c) jangan taruh bar "hit lalu rest panjang" di tengah skor.
>
> **NADA (pelajaran 2026-11-23 — PENTING)**: **simbol akor di skor ABC (`"Dm"`, `"Bb"`, `"C"`) membuat YuE2 SELALU kembali ke kosakata nada yang sama**, walau instrumen/tempo/kunci diganti. Itu sebabnya banyak varian terasa "mirip". Kalau ingin nada benar-benar baru: (1) **jangan tulis simbol akor** — tulis semua aksen eksplisit (`^f`, `_e`, `_b`) dengan `K:C`; (2) pakai **tangga non-diatonik** (phrygian dominant, pentatonik, whole-tone); (3) ganti **ritme dasar** (tressillo 3+3+2, bukan kuart rata / 2-2-4-2-4-2). Contoh penerapan: `music/bgm/export03_ritual/`.
>
> **VARIAN "ANAK TK" vs DEWASA (terukur)**: yang bikin terasa kekanak-kanakan **bukan frekuensi** (centroid 1536 Hz pun bisa terasa begitu), tapi **melodi bernilai rata + 4 nada + diulang identik** = formula nursery rhyme. Perbaikan: masuk **off-beat**, nilai nada **tidak rata** (2/4/6/8), rest sebagai napas, lompatan interval lebar. Tapi kalau ingin **catchy**, motif harus tetap **diulang** — jadi kuncinya bukan "jangan ulang", tapi **ulangi dengan ritme yang tidak rata**.

- **`style` prompt harus TAG PENDEK** (YuE2 dilatih dengan tag pendek; prompt panjang/analitis diabaikan). Instrument di depan, contoh: `anison digital J-rock, distorted guitar, supersaw trance synth arpeggios, fast electronic rock drums, BPM 183`.
- Node `PreviewAny` menampilkan **skor ABC** (not+chord), bukan track instrument. Tidak ada node instrument terpisah — semua kontrol lewat `style`.
- **Regel hak cipta**: hanya **gaya/genre** yang boleh ditiru. **Melodi & lirik wajib orisinal** — jangan ubah/transkripsi lagu berhak cipta (mis. referensi dari file `videoplayback.*` YouTube). Chord progression & teknik arrangement boleh diikuti (tidak berhak cipta).
- **Instrumental LoRA (WAJIB untuk BGM bebas vokal)**: `E:\AI\ComfyUI\models\loras\ar_lora_inst_v3abc_comfyui.safetensors` (203 MB, dari `Mothersuperior/YuE2-instrumental-cot-full-loras`, CC BY-NC 4.0). Dimuat lewat node **LoraLoader di slot CLIP** (`strength_clip 1.0`, `strength_model 0.0`). **Syarat: `cot=full`** = widget `abc` **terisi** + `mode=full` (link `abc` boleh **dilepas** — yang penting widget tidak kosong; kalau kosong, mode jatuh ke `off` dan LoRA tidak bekerja sebagaimana dilatih). Kalau LoRA aktif, `lyrics` cukup `[instrumental]`; jangan taruh lirik/catatan produksi. Ini jaminan instrumental; blok negasi 6 tag hanya jaring pengaman prompt. Contoh penerapan: `music/bgm/yue2_cha_sirin_pat_01.json`.

### Video Export — gambar cover + audio → YouTube

Folders: `E:\Sanctury Music\Yue Trial*\`. ffmpeg: `E:\AI\sound-plan\tools\ffmpeg-shared\ffmpeg-master-latest-win64-gpl-shared\bin\`.

- **Konvensi: master harus lossless** → video **MKV** dengan audio FLAC `-c:a copy` (bit-perfect; MP4 tak menerima FLAC secara standar).
- **Upload YouTube tetap lossy** (YouTube tak terima MKV/FLAC; dia transcoding sendiri) → render **MP4 AAC 320k dari master lossless**.
- Selalu `-t <durasi_audio>` supaya tidak ada ekor hening. Semua detail perintah + cara verifikasi (bit-perfect PCM hash, `loudnorm`, dugaan normalisasi player) di `plan/yue2-install-q8.md` §Video Export.
- MP4 lebih kecil dari FLAC itu **normal** (AAC lossy ~1/4 ukuran), bukan kehilangan bagian.
- **BGM untuk video klip (instrumental scoring)**: semua template BGM ada di **`music/bgm/`**. **Hanya untuk BGM durasi terbatas — tidak berlaku untuk song ber-lirik.** Untuk prompt instrumental, YuE2 selalu mengisi penuh token budget → **output = `max_duration` persis** (kelipatan 0.04; `s × 25` frame). Resep: (1) **pakai instrumental LoRA** (LoraLoader CLIP, `cot=full`) sebagai jaminan bebas vokal — blok negasi 6 tag `instrumental only, no vocals, no singing, no lyrics, no lead voice, wordless` hanya jaring pengaman (terukur: 0.0% vs 22.7% energi vokal); (2) **suplai skor ABC sendiri** (lepas link `abc`, tulis skor di widget) supaya panjang & ending terkendali — `durasi = bar × 4 × 60 / BPM`, akhiri `D16` (hit) + `z16` (sunyi), voice `Vocal` = rests; kalau LoRA aktif jangan lepas link abc (LoRA butuh `cot=full`), pakai `max_duration` + fade untuk kontrol panjang; (3) verifikasi stem vokal <1% (Demucs) & ekor `tail/avg` <0.85; (4) fade/stinger di post hanya cadangan. Detail: `plan/yue2-install-q8.md` §BGM untuk video klip.

**VoxCPM2** (TTS) dan **ACE-Step 1.5** sudah di-remove dari disk beserta model weights, repo, dan package `voxcpm` di `.venv`. Masih terdokumentasi sebagai riset di `01-tts/models/` dan `plan/song-generation-2026.md`.

### Project Structure

```
E:\AI\sound-plan\
  AGENTS.md                  ← AI context (auto-loaded)
  INVENTORY.md               ← Installed tools & models
  apps/                      ← Runnable applications (kosong)
  repos/                     ← Cloned source repos (kosong)
  models/                    ← Downloaded model weights (kosong)
  configs/                   ← Training config YAML files
  data/                      ← Training datasets (not in git)
  logs/                      ← Training logs / TensorBoard
  .venv/                     ← Python virtual environment (Python 3.10)
  01-tts/ ... 21-*/          ← Research documentation per category
  plan/                      ← Implementation plans
  scripts/                   ← Utility scripts
```

---

## Peta Kategori (21 domain)

| # | Folder | Domain | Fokus Utama |
|---|--------|--------|-------------|
| 01 | `01-tts/` | Text-to-Speech | Sintesis suara, voice cloning, prosody control, streaming |
| 02 | `02-stt/` | Speech-to-Text | Transkripsi, diarization, VAD, keyword spotting, alignment |
| 03 | `03-voice-conversion/` | Voice Conversion | Timbre transfer, zero-shot conversion |
| 04 | `04-audio-generation/` | Audio Generation | Music generation, sound effects, controllable audio |
| 05 | `05-audio-processing/` | Audio Processing | Noise reduction, upscaling, source separation, dereverberation |
| 06 | `06-voice-assistant/` | Voice Assistant | LLM+TTS+STT pipeline, voice agents, frameworks |
| 07 | `07-audio-analysis/` | Audio Analysis | Classification, emotion detection, MIR, captioning, bioacoustics |
| 08 | `08-voice-biometrics/` | Voice Biometrics | Speaker verification, anti-spoofing, deepfake detection |
| 09 | `09-neural-codec/` | Neural Codec | AI audio compression (EnCodec, SoundStream, etc.) |
| 10 | `10-lip-sync/` | Lip Sync | Audio-driven facial animation, video dubbing |
| 11 | `11-singing-voice/` | Singing Voice | AI singing synthesis, synth integration |
| 12 | `12-speech-translation/` | Speech Translation | Speech-to-speech, cascade vs E2E, code-switching |
| 13 | `13-spatial-audio/` | Spatial Audio | Binaural, ambisonics, head-tracking, 3D audio |
| 14 | `14-audio-captioning/` | Audio Captioning | Deskripsi konten audio ke teks |
| 15 | `15-keyword-vad/` | Keyword & VAD | Wake word detection, voice activity detection, on-device |
| 16 | `16-audio-editing/` | Audio Editing | Inpainting, text-based audio editing |
| 17 | `17-realtime-streaming/` | Realtime Streaming | WebRTC, low-latency streaming, edge streaming |
| 18 | `18-multimodal-audio-visual/` | Multimodal AV | AV-ASR, AV-diarization, AV-generation |
| 19 | `19-accessibility/` | Accessibility | Assistive listening, speech-to-sign, audio description |
| 20 | `20-gaming-audio/` | Gaming Audio | Procedural audio, adaptive music, voice chat DSP |
| 21 | `21-audio-forensics/` | Audio Forensics | Tampering detection, authentication, enhancement |
| — | `_resources/` | Lintas Domain | Papers, courses, competitions, conferences, tools, VST plugins, glossary |

---

## Konvensi Sub-Folder

Tiap kategori bisa punya kombinasi sub-folder berikut:

| Sub-folder | Isi |
|------------|-----|
| `models/` | Informasi model: paper, repo, checkpoint, arsitektur |
| `datasets/` | Informasi dataset: link download, statistik, lisensi |
| `papers/` | Paper PDF + notes + highlight |
| `benchmarks/` | Hasil benchmark, leaderboard, metrik (MOS, WER, EER, etc.) |
| `notebooks/` | Link Colab / Jupyter notebook, eksperimen |
| `open-source/` | List proyek open-source GitHub (nama, link, deskripsi) |
| `commercial-apis/` | Layanan API berbayar: pricing, fitur, link |
| `deployment/` | Strategi deployment: ONNX, TensorRT, edge, cloud |
| `evaluation/` | Metrik evaluasi, tools pengujian spesifik domain |

**Tidak semua sub-folder wajib ada** — hanya yang relevan dengan domain-nya.

---

## Aturan Konten

- **Format**: Semua konten dalam file `.md`
- **Metadata wajib di tiap file**: `# Judul` + tanggal akses + status (`todo`, `in-progress`, `done`)
- **Link**: Gunakan permalink (commit hash) untuk GitHub, DOI untuk paper
  
### Contoh format file di `models/`:

```markdown
# XTTS-v2
- Paper: https://arxiv.org/abs/2406.04904
- Repo: https://github.com/coqui-ai/TTS
- Status: reviewed
- Added: 2026-05-23
- Notes: Multilingual TTS, voice cloning 6 detik, latency rendah
```

---

## Cara Nambah Kategori Baru

1. Pastikan tidak overlap dengan 21 kategori existing
2. Buat folder `XX-nama-kategori/` dengan sub-folder sesuai relevansi
3. Update file ini — tambah di tabel peta kategori
4. Isi konten minimal: 1 file `README.md` di dalam folder baru

---

## Current Landscape — TTS Models (Last updated: 2026-09-13)

Berdasarkan riset HuggingFace trending + benchmark publik + paper:

### Top Open-Source TTS (ranked by quality + license)

| # | Model | WER EN | SIM EN | Languages | License | Key Edge |
|---|-------|:------:|:------:|:---------:|:------:|-----------|
| 1 | **Qwen3-TTS 1.7B** | 1.24 | 71.7 | 10 | Apache 2.0 | Streaming 97ms, 5M hrs training |
| 2 | **VoxCPM2** 2B | 1.84 | 75.3 | 30 | Apache 2.0 | Tokenizer-free, SIM #2, voice design |
| 3 | **OmniVoice** 0.6B | 1.30 | 72.9 | 600+ | Apache 2.0 | Most languages, fastest RTF 0.025 |
| 4 | **MOSS-TTS** 1.7B | 1.93 | 73.3 | 20 | Apache 2.0 | Ecosystem (dialogue+SFX+realtime+Nano) |
| 5 | **FishAudio S2 Pro** 4B | 0.99 | unpub. | 80+ | Research | Best WER, complex license |
| 6 | **Chatterbox** 0.5B | unpub. | unpub. | 23 | MIT | Emotion exaggeration, easiest to use |
| 7 | **Supertone-3** 99M | unpub. | unpub. | 31 | OpenRAIL | CPU-only, on-device deployment |

Model-model di atas SUDAH di-riset dan diverifikasi. Data detail tersedia di `01-tts/models/`.

### Notable Omissions (why they're not in top list)

| Model | Downloads | Reason excluded |
|-------|:--------:|-----------------|
| **XTTS-v2** | 8.91M | CPML license (non-commercial), no Indonesian, Dec 2023 (stale) |
| **Kokoro-82M** | 11M | No Indonesian, no voice cloning, style presets only |
| **CSM-1B** | 231K | English only, no voice cloning, needs external LLM |
| **Dia-1.6B** | 10K | English only, 10GB VRAM |
| **VibeVoice-1.5B** | 182K | English+Chinese only, research-only (audible disclaimer) |

### For Indonesian + Japanese (current priority)

| # | Model | SIM ID↑ | SIM JP↑ | WER ID↓ | CER JP↓ | License |
|---|-------|:------:|:------:|:------:|:------:|:------:|
| 1 | **VoxCPM2** | 80.0% | 82.8% | 1.36% | 2.40% | Apache 2.0 |
| 2 | **OmniVoice** | 80.5% | 82.8% | 1.97% | 4.03% | Apache 2.0 |
| 3 | Fish S2 Pro | 76.3% | 79.6% | 1.68% | 1.82% | Research |
| 4 | Supertone-3 | ❌ | ❌ | ❌ | ❌ | OpenRAIL |

**→ VoxCPM2 is the top pick: #1 SIM in both languages, Apache 2.0, free voice cloning + voice design.**

### Also Significant

- **GPT-SoVITS** (56K stars): Most popular open-source voice tool — TTS + singing voice conversion, few-shot 1 min, MIT
- **VibeVoice** (42K stars): Microsoft TTS + ASR ecosystem, 90 min long-form, podcast-generation
- **OpenVoice** (36K stars): MIT/MyShell instant voice cloning, zero-shot cross-lingual
- **Spark-TTS** (11K stars): Apache 2.0, LLM-based TTS, bilingual CN+EN
- **STT**: Cohere Transcribe #1 Open ASR Leaderboard, NVIDIA Parakeet v3, Qwen3-ASR, Mega-ASR (robust for noisy audio, May 2026)
- **Music/SFX**: Stable Audio 3.0 (May 20, 2026), AudioX (ICLR 2026), Sony Woosh, **ACE-Step 1.5 (10.4K★, MIT)**, **YuE2 (Sep 10, 2026, CC BY-NC weights)** — frontier quality, editable ABC score
- **Voice Agents**: GPT-Realtime-2 (May 7), TML-Interaction-Small (0.4s full-duplex)

---

## Tips Navigasi Cepat

- **Mau bandingin TTS?** → `01-tts/models/` + `01-tts/benchmarks/`
- **Mau bikin voice bot?** → `06-voice-assistant/pipelines/` + `02-stt/` + `01-tts/`
- **Mau riset paper terbaru?** → `_resources/papers/` atau `XX-kategori/papers/`
- **Mau belajar dari awal?** → `_resources/courses/` + `_resources/tutorials/`
- **Mau deploy di edge?** → `_resources/edge-deployment/` + `XX-kategori/deployment/`
- **Cari TTS untuk bahasa Indonesia/Jepang?** → `01-tts/models/voxcpm2.md`
- **Bersihin audio untuk training?** → `05-audio-processing/source-separation/audio-cleaning-for-tts.md`
- **Bikin lagu (YuE2)?** → template di `E:\AI\ComfyUI\user\default\workflows\music\` + `plan/yue2-install-q8.md`
- **Bikin video YouTube dari lagu?** → `plan/yue2-install-q8.md` §Video Export (lossless MKV master, AAC 320k untuk upload)
- **Bikin BGM buat video klip?** → template di `music/bgm/` + `plan/yue2-install-q8.md` §BGM untuk video klip
