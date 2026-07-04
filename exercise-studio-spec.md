# Weight-Training Studio — Implementation Spec

A single-page, Thai-language reference web app: browse **real demonstration GIFs** of weight-training exercises, filter by body part & equipment, search, and follow a curated **1-day-per-body-part** program with Thai coaching cues. Hand-off spec for implementation.

> **Audience:** the implementer (you). UI copy is **Thai**; this spec is in English. Curated names/cues below are already written in Thai — ship them verbatim.

---

## 1. Goal & scope

- **Mixed scope:** a full searchable library of ~1,290 exercises **plus** a curated recommended 1-day program for each of 6 body parts.
- **Media = real GIFs** of a person performing each movement (not illustrations). This is the whole point — an earlier custom-SVG-animation version was rejected as unclear.
- **Language:** entire UI in Thai. Full-library exercise *names* stay in English (dataset is EN). Thai step-by-step instructions exist **only for curated program exercises**; library-only exercises show muscles + the GIF (no Thai text).

## 2. Data source & the critical media gotcha

- Dataset: `hasaneyldrm/exercises-dataset` on GitHub → `data/exercises.json` (~9.7 MB, **1,324** exercises).
- **Gotcha:** the JSON's `image` and `gif_url` fields are *relative paths* (`images/{id}-{code}.jpg`, `videos/{id}-{code}.gif`) and **the repo does NOT host the media** (its root has only `README.md`, `data/`, `index.html`, `setup.html`; raw media URLs 404). The README instructs users to self-host the media folders.
- **Working media source:** each record has a `media_id` (the original ExerciseDB v1 id, e.g. `2gPfomN`). The official CDN serves the GIF at:

  ```
  https://static.exercisedb.dev/media/{media_id}.gif
  ```

- So: **use the dataset for metadata, build GIF URLs from `media_id` against that CDN.** Ignore the dataset's `image`/`gif_url` fields entirely.
- The CDN is external → in a sandboxed preview the GIFs may be blocked; opening the built file directly in a browser (with internet) always works. Ship a graceful fallback + a top notice (see §7).

## 3. License

ExerciseDB v1 media is **educational / personal, non-commercial only**. Fine for a personal reference tool; do **not** ship in a commercial product. Put a short credit + non-commercial note in the footer.

## 4. Data model (trim the 9.7 MB file before embedding)

Embedding all 1,324 full records is too heavy. Pre-process `exercises.json` into a trimmed array and embed **that** (~170 KB). Keep only these fields per exercise:

| key | meaning | source field |
|---|---|---|
| `id` | dataset id | `id` |
| `n` | display name (English) | `name` |
| `bp` | body-part **group** (mapped, see below) | `body_part` |
| `eq` | equipment **group** (mapped, see below) | `equipment` |
| `tg` | primary target muscle | `target` |
| `sm` | secondary muscles (deduped array) | `secondary_muscles` |
| `m`  | media id → build GIF URL | `media_id` |

GIF URL at runtime: `` `${CDN}${m}.gif` `` where `CDN = "https://static.exercisedb.dev/media/"`.

### 4.1 body_part → group mapping (drop `cardio` and `neck`)

| dataset `body_part` | group `bp` |
|---|---|
| chest | `chest` |
| back | `back` |
| shoulders | `shoulder` |
| upper legs, lower legs | `leg` |
| upper arms, lower arms | `arm` |
| waist | `core` |
| cardio, neck | *excluded* |

### 4.2 equipment → group mapping (for the filter chips)

| rule (lowercased `equipment`) | group `eq` |
|---|---|
| `dumbbell` | `dumbbell` |
| `barbell`, `ez barbell`, `olympic barbell`, `trap bar` | `barbell` |
| contains `machine`, or `cable` | `machine` |
| `body weight`, `assisted` | `bodyweight` |
| everything else (band, kettlebell, medicine ball, etc.) | `other` |

### 4.3 Resulting counts (after trim = **1293** exercises)

- By body group: `arm` 329, `back` 203, `chest` 163, `core` 169, `leg` 286, `shoulder` 143
- By equipment group: `barbell` 180, `bodyweight` 317, `dumbbell` 293, `machine` 299, `other` 204

### 4.4 Trim script (reference)

```python
import json
arr = json.load(open('exercises.json', encoding='utf-8'))
BP = {'chest':'chest','back':'back','shoulders':'shoulder','upper legs':'leg',
      'lower legs':'leg','upper arms':'arm','lower arms':'arm','waist':'core'}
def eqg(e):
    e = e.lower()
    if e == 'dumbbell': return 'dumbbell'
    if e in ('barbell','ez barbell','olympic barbell','trap bar'): return 'barbell'
    if 'machine' in e or e == 'cable': return 'machine'
    if e in ('body weight','assisted'): return 'bodyweight'
    return 'other'
out = []
for x in arr:
    g = BP.get(x['body_part'])
    if not g or not x.get('media_id'): continue
    out.append({'id':x['id'],'n':x['name'],'bp':g,'eq':eqg(x['equipment']),
                'tg':x['target'],
                'sm':list(dict.fromkeys(x.get('secondary_muscles') or [])),
                'm':x['media_id']})
json.dump(out, open('data.json','w'), ensure_ascii=False, separators=(',',':'))
```

## 5. Muscle label map (EN → TH)

Dataset muscle strings are English; render Thai labels, fall back to the raw English if not in the map.

| EN | TH |
|---|---|
| pectorals | อก |
| chest | อก |
| delts | ไหล่ |
| deltoids | ไหล่ |
| serratus anterior | เซอร์ราตัส |
| biceps | ไบเซ็ป |
| triceps | ไตรเซ็ป |
| forearms | ปลายแขน |
| abs | หน้าท้อง |
| obliques | ข้างลำตัว |
| lats | ปีก (Lats) |
| upper back | หลังส่วนบน |
| traps | ทราพ (บ่า) |
| trapezius | ทราพ (บ่า) |
| quads | ต้นขาหน้า |
| quadriceps | ต้นขาหน้า |
| hamstrings | ต้นขาหลัง |
| glutes | สะโพก |
| calves | น่อง |
| adductors | ต้นขาด้านใน |
| abductors | ต้นขาด้านนอก |
| spine | กระดูกสันหลัง |
| core | แกนกลาง |
| hip flexors | กล้ามงอสะโพก |
| ankles | ข้อเท้า |
| feet | เท้า |
| cardiovascular system | ระบบหัวใจ-หลอดเลือด |
| levator scapulae | คอ/สะบัก |
| rear deltoids | ไหล่หลัง |

## 6. Curated 1-day programs (ship verbatim)

Six programs, one per body group. Each row: `media_id` (for the GIF), Thai + English name, sets × reps, rest, target muscles (Thai, first = primary), and 3 Thai coaching cues. **Cues and Thai names are final content — do not translate or paraphrase.**

### 6.1 อก (Chest) — `chest`

*Coach note (Thai UI can show an English or Thai version):* Order heavy compound presses first, finish with fly/cross-over. Pairs well with a triceps day.

| # | media_id | TH name | EN name | sets | reps | rest | muscles (TH) |
|---|---|---|---|---|---|---|---|
| 1 | `EIeI8Vf` | บาร์เบล เบนช์เพรส | Barbell Bench Press | 4 | 6–8 | 120 วิ | อก, ไหล่หน้า, ไตรเซ็ป |
| 2 | `ns0SIbU` | อินไคลน์ ดัมเบลเพรส | Incline Dumbbell Bench Press | 3 | 8–10 | 90 วิ | อกส่วนบน, ไหล่หน้า, ไตรเซ็ป |
| 3 | `T0yTjgW` | แมชชีน เชสเพรส | Machine Chest Press | 3 | 10–12 | 75 วิ | อก, ไตรเซ็ป |
| 4 | `yz9nUhF` | ดัมเบล ฟลาย | Dumbbell Fly | 3 | 12 | 60 วิ | อก |
| 5 | `0CXGHya` | เคเบิล ครอสโอเวอร์ | Cable Cross-over | 3 | 12–15 | 60 วิ | อก |
| 6 | `I4hDWkc` | วิดพื้น | Push-up | 3 | ให้สุดแรง | 60 วิ | อก, ไตรเซ็ป, แกนกลาง |

Cues:

- **บาร์เบล เบนช์เพรส** — นอนหงาย เกร็งสะบักลง ตรึงบ่ากับเบาะ / ลดบาร์ลงกลางอก ข้อศอกทำมุม ~45° / ดันขึ้นจนแขนเกือบตึง บีบอกช่วงบน
- **อินไคลน์ ดัมเบลเพรส** — ตั้งเบาะเอียง 30–45° เน้นอกบน / ดันขึ้นให้ดัมเบลมาชิดกันเล็กน้อยด้านบน / ลงช้าคุมจังหวะ 2 วินาที
- **แมชชีน เชสเพรส** — ปรับที่นั่งให้มือระนาบกลางอก / ดันออกจนสุดแล้วบีบอกค้าง 1 วิ / เหมาะเพิ่มน้ำหนักหนักได้ปลอดภัย
- **ดัมเบล ฟลาย** — งอศอกเล็กน้อยค้างไว้ตลอด / กางแขนเป็นวงกว้างจนรู้สึกยืดที่อก / บีบอกกลับเข้ามาเหมือนกอดต้นไม้
- **เคเบิล ครอสโอเวอร์** — ดึงมือไขว้มาบรรจบกลางลำตัว / บีบอกช่วงจบค้างสั้นๆ / คุมจังหวะกลับ ห้ามปล่อยดีด
- **วิดพื้น** — ลำตัวเป็นเส้นตรง เกร็งท้อง / ลดตัวจนอกเกือบแตะพื้น / เพิ่มยากได้ด้วยยกเท้าสูง

### 6.2 ไหล่ (Shoulders) — `shoulder`

*Coach note (Thai UI can show an English or Thai version):* Press heavy first, then hit all three deltoid heads (front/side/rear) for round shoulders.

| # | media_id | TH name | EN name | sets | reps | rest | muscles (TH) |
|---|---|---|---|---|---|---|---|
| 1 | `kTbSH9h` | บาร์เบล โอเวอร์เฮดเพรส | Barbell Overhead Press | 4 | 6–8 | 120 วิ | ไหล่, ไตรเซ็ป |
| 2 | `znQUdHY` | ดัมเบล โชลเดอร์เพรส | Dumbbell Seated Shoulder Press | 3 | 8–10 | 90 วิ | ไหล่, ไตรเซ็ป |
| 3 | `DsgkuIt` | ลูกเทอรัลเรส | Dumbbell Lateral Raise | 3 | 12–15 | 60 วิ | ไหล่ด้านข้าง |
| 4 | `3eGE2JC` | ฟรอนต์เรส | Dumbbell Front Raise | 3 | 12 | 60 วิ | ไหล่ด้านหน้า |
| 5 | `8DiFDVA` | รีเวิร์สฟลาย (ไหล่หลัง) | Dumbbell Rear Fly | 3 | 12–15 | 60 วิ | ไหล่ด้านหลัง, หลังส่วนบน |
| 6 | `Xy4jlWA` | อาร์โนลด์เพรส | Arnold Press | 3 | 10–12 | 75 วิ | ไหล่, ไตรเซ็ป |

Cues:

- **บาร์เบล โอเวอร์เฮดเพรส** — เกร็งแกนกลาง ก้นและท้อง / ดันบาร์ขึ้นตรงเหนือหัว หลบคางเล็กน้อย / อย่าแอ่นหลังมากเกินไป
- **ดัมเบล โชลเดอร์เพรส** — เริ่มดัมเบลระดับหู ข้อมือตรง / ดันขึ้นจนเกือบชนกันด้านบน / พิงเบาะช่วยคุมหลัง
- **ลูกเทอรัลเรส** — กางแขนออกข้างถึงระดับไหล่ / นำด้วยข้อศอก ไม่ใช่ข้อมือ / ใช้น้ำหนักเบา–กลาง เน้นฟอร์ม
- **ฟรอนต์เรส** — ยกดัมเบลไปด้านหน้าถึงระดับไหล่ / อย่าเหวี่ยงตัวช่วย / เน้นหัวไหล่ด้านหน้า
- **รีเวิร์สฟลาย (ไหล่หลัง)** — โน้มตัวไปข้างหน้าเล็กน้อย / กางแขนออกไปด้านหลัง บีบสะบัก / เน้นหัวไหล่หลังที่มักถูกลืม
- **อาร์โนลด์เพรส** — เริ่มฝ่ามือหันเข้าหาตัว / หมุนข้อมือออกพร้อมดันขึ้นเหนือหัว / คุมจังหวะกลับช้าๆ

### 6.3 หลัง (Back) — `back`

*Coach note (Thai UI can show an English or Thai version):* Include both vertical pulls (pulldown/pull-up) and horizontal pulls (rows). Pairs well with biceps.

| # | media_id | TH name | EN name | sets | reps | rest | muscles (TH) |
|---|---|---|---|---|---|---|---|
| 1 | `ila4NZS` | เดดลิฟต์ | Barbell Deadlift | 4 | 5 | 150 วิ | หลังล่าง, ต้นขาหลัง, สะโพก |
| 2 | `lBDjFxJ` | พูลอัพ | Pull-up | 4 | ให้สุดแรง | 90 วิ | ปีก (Lats), หลัง, ไบเซ็ป |
| 3 | `RVwzP10` | แลทพูลดาวน์ | Lat Pulldown | 3 | 10–12 | 75 วิ | ปีก (Lats), ไบเซ็ป |
| 4 | `eZyBC3j` | บาร์เบล โรว์ | Barbell Bent-over Row | 4 | 8–10 | 90 วิ | หลัง, ปีก, ไบเซ็ป |
| 5 | `fUBheHs` | ซีทเต็ด เคเบิลโรว์ | Seated Cable Row | 3 | 10–12 | 75 วิ | หลัง, ปีก, ไบเซ็ป |
| 6 | `BJ0Hz5L` | ดัมเบล โรว์ | Dumbbell Bent-over Row | 3 | 10 | 75 วิ | ปีก (Lats), หลัง |

Cues:

- **เดดลิฟต์** — หลังตรงตลอด บาร์ชิดหน้าแข้ง / ดันพื้นด้วยส้นเท้า ยกสะโพกพร้อมอก / ล็อกสะโพกด้านบน บีบก้น
- **พูลอัพ** — จับกว้างกว่าไหล่เล็กน้อย / ดึงจนคางพ้นบาร์ นำด้วยข้อศอก / ลงช้าคุมจังหวะเต็มระยะ
- **แลทพูลดาวน์** — อกยืด สะบักลง ดึงบาร์ลงหน้าอกบน / ห้ามเอนตัวหลังมากเกินไป / บีบปีกช่วงจบทุกครั้ง
- **บาร์เบล โรว์** — โน้มตัว ~45° หลังตรง / ดึงบาร์เข้าหาช่วงท้องล่าง / บีบสะบักเข้าหากันช่วงบน
- **ซีทเต็ด เคเบิลโรว์** — นั่งหลังตรง อกผายเล็กน้อย / ดึงเข้าหาสะดือ ข้อศอกชิดลำตัว / ยืดสุดช่วงกลับเพื่อยืดปีก
- **ดัมเบล โรว์** — โน้มตัวหลังขนานพื้น / ดึงดัมเบลขึ้นข้างเอว / เน้นบีบปีกทีละข้าง

### 6.4 ขา (Legs) — `leg`

*Coach note (Thai UI can show an English or Thai version):* Squat/deadlift are the core; follow with quad/ham isolation, finish with calves.

| # | media_id | TH name | EN name | sets | reps | rest | muscles (TH) |
|---|---|---|---|---|---|---|---|
| 1 | `qXTaZnJ` | บาร์เบล สควอต | Barbell Full Squat | 4 | 6–8 | 150 วิ | ต้นขาหน้า, สะโพก, ต้นขาหลัง |
| 2 | `V07qpXy` | เลกเพรส | Leg Press | 3 | 10–12 | 90 วิ | ต้นขาหน้า, สะโพก |
| 3 | `wQ2c4XD` | โรมาเนียน เดดลิฟต์ | Romanian Deadlift | 3 | 8–10 | 90 วิ | ต้นขาหลัง, สะโพก |
| 4 | `IZVHb27` | วอล์คกิ้ง ลันจ์ | Walking Lunge | 3 | 12/ข้าง | 75 วิ | ต้นขาหน้า, สะโพก |
| 5 | `my33uHU` | เลกเอกซ์เทนชัน | Leg Extension | 3 | 12–15 | 60 วิ | ต้นขาหน้า |
| 6 | `17lJ1kr` | เลกเคิร์ล | Lying Leg Curl | 3 | 12–15 | 60 วิ | ต้นขาหลัง |
| 7 | `ykUOVze` | คาล์ฟเรส | Standing Calf Raise | 4 | 15–20 | 45 วิ | น่อง |

Cues:

- **บาร์เบล สควอต** — บาร์วางหลังบน เท้ากว้างระดับไหล่ / ย่อจนต้นขาขนานพื้น เข่าตามปลายเท้า / ดันส้นเท้าขึ้น อกตั้ง
- **เลกเพรส** — วางเท้ากลางแป้น หลังแนบเบาะ / ย่อจนเข่า ~90° ก้นไม่ยกลอย / ดันขึ้นโดยไม่ล็อกเข่าแรง
- **โรมาเนียน เดดลิฟต์** — เข่างอเล็กน้อยค้างไว้ / ดันสะโพกไปหลัง เลื่อนบาร์ลงตามขา / ตึงต้นขาหลังแล้วดันสะโพกกลับ
- **วอล์คกิ้ง ลันจ์** — ก้าวยาว ย่อจนเข่าหลังเกือบแตะพื้น / ลำตัวตั้งตรง คุมสมดุล / ดันด้วยส้นเท้าหน้า
- **เลกเอกซ์เทนชัน** — เหยียดขาจนสุด บีบต้นขาหน้า / ลงช้า อย่าปล่อยกระแทก / เน้นแยกกล้ามต้นขาหน้า
- **เลกเคิร์ล** — งอเข่าให้ส้นเข้าหาก้น / บีบต้นขาหลังช่วงสุด / คุมจังหวะกลับช้าๆ
- **คาล์ฟเรส** — เขย่งจนสุด บีบน่องค้าง 1 วิ / ลดส้นต่ำกว่าระดับเพื่อยืดเต็ม / เล่นเรพสูงเน้นความล้า

### 6.5 แขน (Arms) — `arm`

*Coach note (Thai UI can show an English or Thai version):* Alternate biceps/triceps (supersets work well) to save time and get a strong pump.

| # | media_id | TH name | EN name | sets | reps | rest | muscles (TH) |
|---|---|---|---|---|---|---|---|
| 1 | `25GPyDY` | บาร์เบล เคิร์ล | Barbell Curl | 3 | 8–10 | 75 วิ | ไบเซ็ป |
| 2 | `NbVPDMW` | ดัมเบล เคิร์ล | Dumbbell Biceps Curl | 3 | 10–12 | 60 วิ | ไบเซ็ป |
| 3 | `slDvUAU` | แฮมเมอร์ เคิร์ล | Hammer Curl | 3 | 10–12 | 60 วิ | ไบเซ็ป, ปลายแขน |
| 4 | `3ZflifB` | ไตรเซ็ป พุชดาวน์ | Cable Triceps Pushdown | 3 | 12–15 | 60 วิ | ไตรเซ็ป |
| 5 | `h8LFzo9` | สกัลครัชเชอร์ | Barbell Skull Crusher | 3 | 10–12 | 75 วิ | ไตรเซ็ป |
| 6 | `b6hQYMb` | พรีชเชอร์ เคิร์ล | Preacher Curl | 3 | 10–12 | 60 วิ | ไบเซ็ป |
| 7 | `7aVz15j` | ไตรเซ็ป ดิพส์ | Triceps Dips | 3 | ให้สุดแรง | 75 วิ | ไตรเซ็ป, อก |

Cues:

- **บาร์เบล เคิร์ล** — ข้อศอกแนบลำตัว ไม่แกว่งตัว / ม้วนขึ้นบีบไบเซ็ปช่วงบน / ลงช้าเต็มระยะ
- **ดัมเบล เคิร์ล** — ม้วนพร้อมบิดข้อมือขึ้นเล็กน้อย / ห้ามเหวี่ยงไหล่ช่วย / สลับข้างหรือพร้อมกันได้
- **แฮมเมอร์ เคิร์ล** — จับแบบฝ่ามือหันเข้าหากัน / เน้นไบเซ็ปด้านนอกและปลายแขน / คุมจังหวะทั้งขึ้นและลง
- **ไตรเซ็ป พุชดาวน์** — ข้อศอกแนบลำตัวตลอด / ดันลงจนแขนตึง บีบไตรเซ็ป / ปล่อยขึ้นช้าๆ ไม่ให้ศอกกาง
- **สกัลครัชเชอร์** — นอนหงาย ลดบาร์ลงใกล้หน้าผาก / ศอกชี้ขึ้นค้างไว้ ไม่กาง / เหยียดขึ้นบีบไตรเซ็ป
- **พรีชเชอร์ เคิร์ล** — วางแขนบนแป้น ล็อกศอก / ม้วนขึ้นเต็มระยะ ไม่โกง / ลงช้าจนแขนเกือบตึง
- **ไตรเซ็ป ดิพส์** — ตัวตั้งตรงเน้นไตรเซ็ป / ลดตัวจนศอก ~90° / ดันขึ้นจนแขนเกือบตึง

### 6.6 หน้าท้อง (Core) — `core`

*Coach note (Thai UI can show an English or Thai version):* Train at the end of a session or as a separate 2–3x/week block. Prioritise form over reps.

| # | media_id | TH name | EN name | sets | reps | rest | muscles (TH) |
|---|---|---|---|---|---|---|---|
| 1 | `hCjGsRQ` | แพลงก์ | Plank | 3 | 45 วิ | 45 วิ | หน้าท้อง, แกนกลาง |
| 2 | `TFqbd8t` | ครันช์ | Crunch | 3 | 15–20 | 45 วิ | หน้าท้อง |
| 3 | `I3tsCnC` | แฮงกิ้ง เลกเรส | Hanging Leg Raise | 3 | 12–15 | 60 วิ | หน้าท้อง, แกนกลาง |
| 4 | `q2ADGqV` | เคเบิล ไซด์ครันช์ | Cable Side Crunch | 3 | 15/ข้าง | 45 วิ | ข้างลำตัว, หน้าท้อง |
| 5 | `XVDdcoj` | รัสเซียน ทวิสต์ | Russian Twist | 3 | 20 | 45 วิ | ข้างลำตัว, หน้าท้อง |
| 6 | `2gPfomN` | ซิทอัพ | 3/4 Sit-up | 3 | 15–20 | 45 วิ | หน้าท้อง |

Cues:

- **แพลงก์** — ลำตัวเป็นเส้นตรง เกร็งท้อง+ก้น / อย่าให้สะโพกตกหรือยกสูง / หายใจสม่ำเสมอ
- **ครันช์** — ม้วนตัวช่วงบนขึ้น เน้นบีบท้อง / อย่าดึงคอด้วยมือ / ลงช้า คุมจังหวะ
- **แฮงกิ้ง เลกเรส** — ห้อยตัวจากบาร์ ไม่แกว่ง / ยกขาขึ้นด้วยแรงท้อง / ลงช้าควบคุม
- **เคเบิล ไซด์ครันช์** — ยืนข้างเครื่อง จับเชือก / งอลำตัวด้านข้างด้วยกล้ามท้องข้าง / คุมจังหวะกลับ
- **รัสเซียน ทวิสต์** — เอนหลังเล็กน้อย เกร็งท้อง / บิดลำตัวแตะซ้าย–ขวาสลับ / ไม่เหวี่ยงแขน
- **ซิทอัพ** — ม้วนตัวขึ้นจนลำตัวทำมุม ~45° / เน้นใช้แรงท้อง ไม่ดึงคอ / ลงช้ากลับตำแหน่งเริ่ม

## 7. UI / UX spec

Single page, dark "training console" aesthetic. Sections top-to-bottom:

1. **Header** — brand title (EN display font + Thai subtitle) and a one-line Thai description.
2. **Top notice (important):** Thai text telling the user GIFs load from an external CDN (needs internet) and that if they don't show in the in-chat preview they should download the file and open it in a browser. Also state non-commercial/educational use.
3. **Body-part tabs** — 6 tabs: อก / ไหล่ / หลัง / ขา / แขน / หน้าท้อง (each shows EN label + Thai). Selecting a tab drives both the program panel and the library below.
4. **Equipment filter chips** — ทั้งหมด / ดัมเบล / เครื่อง / บาร์เบล / บอดี้เวท / อื่นๆ. `ทั้งหมด` (all) is mutually exclusive with the rest; the others are additive (multi-select). Empty selection falls back to `all`.
5. **Search box** — filters the library by case-insensitive substring on the English `n`. Debounce ~180 ms.
6. **Program panel** (for the selected body part): a hero showing the first exercise's GIF, plus an ordered list of the curated exercises. Each row shows Thai name + English sub-label + `sets × reps` and `rest` pills. Clicking a row opens the modal. Below the list, a Thai coach note.
7. **Library grid** — responsive card grid (`minmax(200px,1fr)`), filtered by tab + equipment + search. Each card: square GIF stage, equipment badge, English name, Thai target muscle. **Paginate at 24 per page** with a Thai "แสดงเพิ่ม (N ท่า)" (show more) button — do NOT render all ~300 GIFs at once. Use `loading="lazy"` on every `<img>`.
8. **Modal** (click any card or program row): large GIF, English name, equipment badge; for **curated** exercises show sets/reps/rest pills + the 3 Thai cues + muscle tags (primary highlighted); for **library-only** exercises show a Thai note that step-by-step Thai text exists only for the recommended program, plus the muscle tags (target + secondary). Close on ✕, backdrop click, or Esc.
9. **Footer** — data/media credit (ExerciseDB v1 via the dataset), educational-use note, and a safety line (warm up, form before load, rest 48 h/group).

### 7.1 GIF rendering + fallback (required)

Every GIF is an `<img loading="lazy" src="${CDN}${m}.gif">`. On `error`, hide the image and reveal a fallback tile in the same box: a dumbbell glyph + the exercise name + a small Thai hint "เปิดไฟล์ในเบราว์เซอร์เพื่อดูภาพเคลื่อนไหว". This keeps the layout intact when the CDN is blocked.

```html
<div class="stage">
  <img src="https://static.exercisedb.dev/media/MEDIA_ID.gif" alt="NAME" loading="lazy"
       onerror="this.style.display='none';this.nextElementSibling.style.display='flex';">
  <div class="fallback"><!-- glyph -->NAME<br><small>เปิดไฟล์ในเบราว์เซอร์เพื่อดูภาพเคลื่อนไหว</small></div>
</div>
```

### 7.2 Design tokens

- Fonts: **Barlow Condensed** (600/700) for display/EN labels, **Noto Sans Thai** (400–700) for body.
- Palette (dark): bg `#0d1015`, surface `#161b24` / `#1d2430`, lines `#28303d` / `#333d4d`, text `#e9edf2`, muted `#8b97a7`, **mint accent `#35e0b3`** (dim `#1c6f5a`), heat/primary-muscle `#ff7a3c`.
- Rounded corners ~14–16 px, soft shadow `0 18px 40px -22px rgba(0,0,0,.8)`. GIF stages sit on a **white** background (the GIFs are on white) — keep card media backgrounds white/light.
- Mobile: collapse the program panel to one column (hero first); modal to one column.

## 8. State & behavior summary

```
state = { part: 'chest', eq: Set(['all']), q: '', shown: 24 }
```
- Changing `part` or `eq` or `q` resets `shown` to 24 and re-renders program + grid.
- `byId[media_id]` lookup map for O(1) modal data.
- Program lookup by media_id (scan the 6 arrays) so a program row and a library card can share the modal.

## 9. Build / deliverable

- Single self-contained `.html` file (inline CSS + JS + embedded trimmed JSON). No build step, no external JS libs; only Google Fonts + the GIF CDN are external.
- **Do not** use localStorage/sessionStorage.
- Embed the trimmed dataset as a JS const (`const DATA = [...]`) and the 6 curated programs as a JS object keyed by group.

## 10. Acceptance checklist

- [ ] 6 body-part tabs switch both program + library.
- [ ] Equipment chips (all-vs-multi) and search filter the library correctly; counts update.
- [ ] Library paginates 24/page; GIFs lazy-load; broken GIFs show the fallback tile.
- [ ] Each curated program shows Thai names, sets/reps/rest, and opens a modal with 3 Thai cues + muscle tags.
- [ ] Library-only exercises open a modal with muscles + the "Thai text only for recommended program" note.
- [ ] Top notice + footer credit/non-commercial note present.
- [ ] Works when the file is opened directly in a browser (GIFs animate).
