---
type: build
game: "Ragnarok Online 3"
build_name: "RG Tank — เก็บเวลคนเดียว"
active: true
version: "ก่อนเปิดตัว (ข้อมูล ณ 2026-12-10)"
---

# 🛡️ RG Tank — ลำดับอัปสกิล (เก็บเวลคนเดียว)

> [!abstract] แนวเล่น
> ถือโล่ → รวมมอนราว 5 ตัว → ให้มอนตีเราเพื่อสะท้อนดาเมจ → ปิดด้วยสกิลตีหมู่

> [!warning] ลำดับนี้ Claude จัดให้จากตัวเลขสกิลและเงื่อนไขปลดล็อก
> ไม่ใช่บิลด์จากผู้เล่นที่ทดสอบจริง · ยังไม่รู้ว่ารีเซ็ตสกิลเสียเงินไหม · จำนวนแต้มต่อคลาสประมาณไว้ด้านล่าง

> [!caution] เวอร์ชันข้อมูล
> จาก Ragnarok Wiki (เว็บแฟน) ดึงเมื่อ 2026-12-10 · วิกิไม่ระบุว่าเป็นเทสต์รอบไหน
> ค่า Lv 1 ที่เทียบได้ตรงกับ RO3 Atlas (ราว ต.ค. 2026) · **เช็กใหม่หลัง Evolution Test (ม.ค. 2027)**

## หลัก 3 ข้อ

1. **ต้องถือโล่ตลอด** — ลดดาเมจมอน 30% → 40% → 50% ทำงานเฉพาะตอนถือโล่
2. **เก็บแต้มแรกของหลายสกิลก่อน** — บางตัวได้ผลเกินครึ่งตั้งแต่ Lv 1 (Auto Guard Lv 1 = +55, Lv 10 = +100)
3. **อย่าพลาดสกิล 🔑** — ขาดตัวเดียวจะเปิดสกิลหลักของ Royal Guard ไม่ได้

```mermaid
graph LR
  AG[Auto Guard 5] --> SM[Smite 3] --> SB3[Shield Boomerang 3] --> SR1[Shield Reflect 1] --> DV[Devotion 1] --> BC[Battle Chant 10] --> RD[Reflect Damage 5] --> ED[Earth Drive 5]
  SR1 --> SR3[Shield Reflect 3] --> RD
  SB3 --> SB5[Shield Boomerang 5] --> RS[Rapid Smiting 10] --> PSB[Powerful Shield Bash 5] --> SP[Shield Press 5]
```

## 🎯 ถ้าแต้มจำกัด ใช้ตารางนี้

ไกด์เทสต์จีน (ส.ค. 2026) อัปคลาสแรกรวมราว **40 แต้ม** และคลาสถัดๆ ไปราว **30 แต้ม** (Claude บวกจากบิลด์ตัวอย่าง ไม่ใช่ตัวเลขที่เกมประกาศ)

| คลาส | แต้ม | อัปแบบนี้ |
|---|---|---|
| Swordsman | 40 | Sword Smash 1 · Increase Recuperative Power 1 · Bash 10 · Fatal Blow 1 · Magnum Break 10 · Provoke 10 · Endure 7 |
| Crusader | 30 | Monster Resistance 1 · Auto Guard 5 · Smite 3 · Shield Boomerang 5 🔑 · Shield Reflect 3 🔑 · Devotion 1 🔑 · Riding 1 · Holy Cross 5 · Grand Cross 6 — **ไม่ได้ Faith** |
| Paladin | 30 | Advanced Monster Resistance 1 · Rapid Smiting 10 🔑 · Battle Chant 10 🔑 · Fountain of Life 9 — **ไม่ได้ Crest of Light** |
| Royal Guard | 30 | ตามตารางช่วงที่ 4 (27) + Shield Block 3 |

ตารางแต่ละช่วงด้านล่างคือแบบเต็ม ใช้เมื่อแต้มจริงมากกว่านี้ · ไกด์จีนอัป Swordsman ต่างไปเล็กน้อย: Bash 10, Magnum Break 10, Provoke 5, Endure 5, Sword Mastery 9 · [ที่มา](https://ycnq04g75rww.feishu.cn/wiki/LC7kwLPoyi1pNkkfIevcAz3Wnzc)

## ช่วงที่ 1 — Swordsman

| # | รูป | สกิล | อัปถึง | แต้ม (สะสม) | ทำไม |
|---|---|---|---|---|---|
| 1 | ![Sword Smash\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_swordhitattack.png) | **Sword Smash** | Lv 1 | 1 (1) | +300 แบบคงที่ แรงมากตอน PATK ยังต่ำ |
| 2 | ![Increase Recuperative Power\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_increase_hp_recovery.png) | **Increase Recuperative Power** | Lv 1 | 1 (2) | แต้มแรกได้ฟื้น 1%+55 ทุก 5 วิ แต้มต่อไปได้เพิ่มแค่ +5 |
| 3 | ![Bash\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_bash.png) | **Bash** | Lv 5 | 5 (7) | ปลดล็อก Fatal Blow และ Magnum Break |
| 4 | ![Fatal Blow\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_bash.png) | **Fatal Blow** | Lv 1 | 1 (8) | 1 แต้มได้ตัวคูณ +5% เท่ากับอัป Bash อีก 5 เลเวล |
| 5 | ![Magnum Break\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_magnum_break.png) | **Magnum Break** | Lv 10 | 10 (18) | สกิลตีหมู่ตัวแรก · ตีธรรมดาเป็นธาตุไฟได้ตลอด เพราะ CD เท่ากับเวลาบัฟ |
| 6 | ![Provoke\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_provoke.png) | **Provoke** | Lv 5 | 5 (23) | รวมมอนสูงสุด 10 ตัว และปลดล็อก Endure |
| 7 | ![Endure\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_endure.png) | **Endure** | Lv 1 | 1 (24) | แต้มแรกได้ DEF/MDEF +55 แล้ว |
| 8 | ![Provoke\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_swordman_provoke.png) | **Provoke** | Lv 10 | 5 (29) | ดาเมจตอนรวมมอนและ DEF เพิ่ม |

**แต้มเหลือ:** Endure → Increase Recuperative Power → Bash · **ข้าม:** Sword Mastery (PATK +1 ต่อแต้ม)

## ช่วงที่ 2 — Crusader

| # | รูป | สกิล | อัปถึง | แต้ม (สะสม) | ทำไม |
|---|---|---|---|---|---|
| 1 | ![Monster Resistance\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_tank.png) | **Monster Resistance** | Lv 1 | 1 (1) | ลดดาเมจมอน 30% คุ้มที่สุดในคลาสนี้ · ต้องถือโล่ |
| 2 | ![Auto Guard\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_guard.png) | **Auto Guard** | Lv 5 | 5 (6) | บัฟหลัก และปลดล็อก Smite |
| 3 | ![Smite\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_smite.png) | **Smite** | Lv 5 | 5 (11) | แทน Bash: Lv 5 แรงกว่า Bash Lv 10 และไม่มี CD ไม่เสีย SP |
| 4 | ![Riding\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_knight_peco_ride.png) | **Riding** | Lv 1 | 1 (12) | เดินเร็วขึ้น |
| 5 | ![Shield Boomerang\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_paladin_shieldboomerang.png) | **Shield Boomerang** | Lv 3 | 3 (15) | ดึงมอนจากระยะ 8 ม. และปลดล็อก Shield Reflect |
| 6 | ![Shield Reflect\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_shieldreflect.png) | **Shield Reflect** | Lv 3 | 3 (18) | ดาเมจฟรีตอนโดนตี · 🔑 ต้อง Lv 3 เพื่อ Reflect Damage |
| 7 | ![Holy Cross\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_holycross.png) | **Holy Cross** | Lv 5 | 5 (23) | ทางผ่านไป Grand Cross |
| 8 | ![Grand Cross\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_grandcross.png) | **Grand Cross** | Lv 10 | 10 (33) | สกิลฟาร์มหมู่หลักของคลาสนี้ · เสีย HP 150 ต่อครั้ง ดู HP ด้วย |
| 9 | ![Shield Boomerang\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_paladin_shieldboomerang.png) | **Shield Boomerang** | Lv 5 | 2 (35) | 🔑 ต้องมีเพื่อ Rapid Smiting |
| 10 | ![Devotion\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_sacrifice.png) | **Devotion** | Lv 1 | 1 (36) | 🔑 ต้องมีเพื่อ Battle Chant |
| 11 | ![Faith\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_paladin_faith.png) | **Faith** | Lv 10 | 10 (46) | Max HP +1,000 |

**แต้มเหลือ:** Auto Guard 10 → Shield Reflect 10 → Defending Aura

**ถ้าแต้มไม่พอ:** ตัด Faith ก่อน แล้วลด Grand Cross ลง ห้ามตัดตัวที่มี 🔑

❓ **Heal:** ใช้ MATK ซึ่งแทงค์น่าจะมีน้อย แต่ได้ค่าคงที่ +135 และ CD สั้น ถ้าเลือดไม่พอลองลง Healing Skills 1 + Heal 1

## ช่วงที่ 3 — Paladin

| # | รูป | สกิล | อัปถึง | แต้ม (สะสม) | ทำไม |
|---|---|---|---|---|---|
| 1 | ![Advanced Monster Resistance\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_tank.png) | **Advanced Monster Resistance (40%)** | Lv 1 | 1 (1) | ลดดาเมจมอนเป็น 40% |
| 2 | ![Rapid Smiting\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_paladin_rapidsmiting.png) | **Rapid Smiting** | Lv 10 | 10 (11) | สกิลตีหลัก ไม่มี CD ใช้ SP 5 · 🔑 ต้อง Lv 10 เพื่อ Powerful Shield Bash |
| 3 | ![Battle Chant\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_paladin_battlechant.png) | **Battle Chant** | Lv 10 | 10 (21) | 🔑 ต้อง Lv 10 เพื่อ Reflect Damage · ลดพลังโจมตีมอนรอบตัว |
| 4 | ![Fountain of Life\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_shrink.png) | **Fountain of Life** | Lv 10 | 10 (31) | Max HP +2,000 |
| 5 | ![Crest of Light\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_shrink.png) | **Crest of Light** | Lv 10 | 10 (41) | ASPD และ DEF · แต้มแรกได้ ASPD +11% แล้ว |

**ถ้าแต้มไม่พอ:** ตัด Crest of Light ก่อน · **ข้าม:** Sacrifice, Gloria Domini

## ช่วงที่ 4 — Royal Guard (เก็บเวลคนเดียว)

| # | รูป | สกิล | อัปถึง | แต้ม (สะสม) | ทำไม |
|---|---|---|---|---|---|
| 1 | ![Advanced Monster Resistance\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_crusader_tank.png) | **Advanced Monster Resistance (50%)** | Lv 1 | 1 (1) | ลดดาเมจมอนเป็น 50% |
| 2 | ![Reflect Damage\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_reflectdamage.png) | **Reflect Damage** | Lv 5 | 5 (6) | ⭐ หัวใจของการฟาร์ม ยิ่งโดนรุมยิ่งได้ดาเมจ |
| 3 | ![Earth Drive\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_earthdrive.png) | **Earth Drive** | Lv 5 | 5 (11) | ⭐ ตัวคูณตีหมู่สูงสุดของสายโล่ และดึง aggro ได้ |
| 4 | ![Powerful Shield Bash\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_shieldattack.png) | **Powerful Shield Bash** | Lv 5 | 5 (16) | แทน Rapid Smiting · ไม่เสีย SP · ไว้เก็บตัวที่เหลือ |
| 5 | ![Union\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_banding.png) | **Union** | Lv 1 | 1 (17) | ปลดล็อก Gryphon |
| 6 | ![Divine Insight\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_inspiration.png) | **Divine Insight** | Lv 5 | 5 (22) | HP +10% PATK +5% ช่วง 10 วิ ใช้ตอนรวมมอนเสร็จ |
| 7 | ![Shield Press\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_shieldpress.png) | **Shield Press** | Lv 5 | 5 (27) | สตันมอนตัวใหญ่ |

## ช่วงที่ 5 — เริ่มเข้าปาร์ตี้ / ลงดัน

| # | รูป | สกิล | อัปถึง | แต้ม (สะสม) | ทำไม |
|---|---|---|---|---|---|
| 1 | ![Shield Block\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_shieldspell.png) | **Shield Block** | Lv 5 | 5 (5) | กันท่าหนักของบอส และปลดล็อก King's Grace |
| 2 | ![King's Grace\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_kingsgrace.png) | **King's Grace** | Lv 5 | 5 (10) | รับดาเมจแทนเพื่อน 4 คน |
| 3 | ![Shield Defense\|44](https://potagustokolangmaglaro.github.io/rothenewworld/ro3/skills/icon_skill_royalguard_shielderection.png) | **Shield Defense** | Lv 5 | 5 (15) | กันทีมและผลักศัตรู · ต้องขี่ Gryphon |

## วิธีฟาร์มตอนเป็น Royal Guard

1. **เปิดบัฟ 120 วิ:** Auto Guard · Reflect Damage · Battle Chant · Shield Reflect
2. **รวมมอน:** Provoke (สูงสุด 10 ตัว) · Shield Boomerang ดึงตัวไกล
3. **ยืนให้มอนตี:** Reflect Damage สะท้อนใส่ 5 ตัวพร้อมกัน สูงสุดวินาทีละ 2 ครั้ง = ตามทฤษฎี PATK 80% ต่อวินาทีต่อตัวที่ Lv 5
4. **ตีหมู่:** Divine Insight → Earth Drive → Grand Cross → Magnum Break
5. **เก็บตัวที่เหลือ:** Powerful Shield Bash รัวๆ · ครบ 20 stack จะได้ Ultra Shield Bash 3 ครั้ง

รวมราว 5 ตัวก็พอ เพราะสกิลตีหมู่เกือบทั้งหมดโดนสูงสุด 5 ตัว ตัวที่เกินมาจะตีเราโดยแทบไม่โดนสวน

## ยังไม่รู้ ต้องเช็กในเกม

- [ ] แต้มสกิลต่อคลาสที่แน่นอน (ตอนนี้ประมาณ 40/30/30/30) และกลับมาอัปสกิลคลาสเก่าหลังเปลี่ยนอาชีพได้ไหม
- [ ] รีเซ็ตสกิลฟรีหรือเสียเงิน
- [ ] Shield Reflect กับ Reflect Damage ทำงานพร้อมกันได้ไหม
- [ ] สกิล Swordsman (Bash, Sword Smash, Magnum Break) ใช้กับอาวุธอะไรได้บ้าง
- [ ] Monster Resistance ได้อัตโนมัติหรือต้องใช้แต้ม
- [ ] สเตตัสที่ควรลงเท่าไหร่ (ร่างไว้แล้วใน [[10-Games/Ragnarok-Online-3/05-Builds/RG-Tank-แผนเล่น-Lv1|แผนเล่น]]) — เกมแนะนำ VIT + STR ใน Pioneer Test · สกิลโล่คิดดาเมจจาก PATK และ Earth Drive มีค่า "Vitality Resonance" จึงน่าจะได้ผลจาก VIT ด้วย แต่ยังไม่รู้สูตร
- [ ] Shield Block Lv 2–5 ได้อะไรเพิ่ม (คำอธิบายเหมือนกันทุกเลเวล)

---

→ [[10-Games/Ragnarok-Online-3/05-Builds/RG-Skills|สกิลทั้งหมดพร้อมรูป]] · ← [[10-Games/Ragnarok-Online-3/05-Builds/Royal-Guard|กลับหน้า Royal Guard]]
