---
type: build
game: "Path of Exile 2"
build_name: "Smith of Kitava Shield Wall — คอมโบสกิลแต่ละช่วง"
version: "PoE2 1.0 · ลีก Conquerors of Wraeclast · ไกด์อัปเดต 2026-12-15 · ดึงข้อมูล 2026-12-16"
source: "Lundburgerr — [1.0] Shield Wall Smith Leaguestarter (Mobalytics) + คำอธิบายสกิลใน PoB PoE2 v0.26.0"
tags: [build, poe2, warrior, combo]
---

# ⚔️ Smith of Kitava Shield Wall — คอมโบสกิลแต่ละช่วง

> [!info] ที่มาและสิ่งที่ผมเรียบเรียงเอง
> - **จากไกด์โดยตรง:** วิธีเล่น Rolling Slam + Boneshatter (Act 1) และวิธีเล่นหลัง Lv 22 ("How it Plays": วางกำแพงแล้วใช้ Warcry หรือ Shield Charge · สู้บอส: Totem → Infernal Cry + Fortifying Cry → Shield Wall รัวๆ → Sunder → วนซ้ำ)
> - **ผมเรียบเรียงเพิ่ม:** ลำดับกดละเอียดในแต่ละช่วง ปุ่มแนะนำ และคอมโบช่วงอื่นที่ไกด์ไม่ได้เขียน ผมต่อจากคำอธิบายสกิลในข้อมูลเกมของ PoB (เช่น "Slam, Warcry, Shield Charge ทำให้กำแพงแตก") **ยังไม่ได้ลองในเกม** ถ้าเล่นแล้วไม่ลื่นให้ปรับได้
> - สกิลและ support ที่ใช้แต่ละช่วงตรงกับ [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-แผนเล่น-Lv1|แผนเล่นตั้งแต่ Lv 1]]

## 🔑 กลไกที่ทำให้คอมโบทำงาน

อ่านตารางนี้ก่อน คอมโบทุกช่วงต่อกันด้วยกลไกเหล่านี้

| กลไก | มาจาก | ทำแล้วได้อะไร |
|---|---|---|
| **Primed for Stun → Heavy Stun** | Rolling Slam ปั๊มแถบมึน · Boneshatter ตีมอนที่มีลูกกลมสีขาว | Boneshatter ทำ Heavy Stun → **คลื่นระเบิดดาเมจแรงเป็นวง** + ได้ **Endurance Charge** (มอน rare/บอสให้หลายลูก) |
| **Endurance Charge ข้าม cooldown** | Infernal Cry · Intimidate · Fortifying Cry | Warcry ติด cooldown อยู่ก็**กดได้อีก** โดยจ่าย Endurance Charge 1 ลูก |
| **Empower** | Warcry ทุกตัว | การตีประชิดครั้งถัดไป**แรงขึ้นหรือมีผลพิเศษ** · Shield Wall นับเป็นการตีประชิด จึงถูก Empower ได้ |
| **กำแพงแตก** | Slam · Warcry · Shield Charge | **กำแพง Shield Wall ทุกชิ้นแตกพร้อมกันและระเบิด** ใส่มอนรอบๆ นี่คือดาเมจหลักของบิลด์ |
| **Shield Wave** | Fortifying Cry | หลังตะโกน การโจมตีด้วยโล่ครั้งถัดๆ ไป (Shield Wall, Shield Charge) **ปล่อยคลื่นโล่เพิ่ม** + ได้ Guard ซับดาเมจ |
| **Rage จ่ายแทน cooldown** | Raging Cry ให้ Rage · Enraged Warcry ใช้ Rage | Fortifying Cry **กดซ้ำได้เรื่อยๆ** ตราบที่ Rage ยังพอ |
| **Sundered Armour** | Sunder ตีมอนที่เกราะแตกหมด (Fully Broken Armour) | มอน**รับดาเมจกายภาพเพิ่มอีกชั้น** ใช้ตอนสู้บอส |
| **สลับชุดอาวุธเอง** | Warcry อยู่ชุดอาวุธ 2 · ที่เหลือชุด 1 | กด Warcry เกมสลับไปชุด 2 ให้เอง → ได้โบนัสพาสซีฟ Warcry · ตีต่อสลับกลับชุด 1 → ได้โบนัสตี |

> [!tip] ปุ่มในตารางเป็นแค่ตัวอย่าง
> PoE2 ตั้งสกิลได้ที่เมาส์ซ้าย เมาส์กลาง เมาส์ขวา และ Q W E R T (กด Ctrl ค้างได้อีกแถว) จัดใหม่ตามมือได้ หลักคือ **สกิลที่กดบ่อยสุดไว้ที่เมาส์**

---

## 1️⃣ Act 1 — Lv 1 ถึง 13 (คทาสองมือ ก่อนได้ Perfect Strike)

### ปุ่มแนะนำ

| ปุ่ม | รูป | สกิล | ทำแล้วได้อะไร |
|---|---|---|---|
| เมาส์ซ้าย | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteBoneshatter.webp) | Boneshatter | ปุ่มที่กดบ่อยสุด ไว้ตามเก็บมอนที่ใกล้มึน |
| เมาส์ขวา | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteDoubleSlam.webp) | Rolling Slam (Lv 1) | เปิดฉาก ปั๊มแถบมึน + กลิ้งเข้าฝูง |
| เมาส์กลาง | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/TwoHandMaceDefaultSkill.webp) | Mace Strike | ตีบอส/rare ตัวเดียว |
| Q | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteInfernalCry.webp) | Infernal Cry | Empower + มอนตายระเบิดไฟ |
| W | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/DuelistInsultingCry.webp) | Intimidate | Empower ให้ตีแล้วปล่อยคลื่นกระแทก |
| E | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/SorceressFrostBomb.webp) | Frost Bomb | ลดค่าต้านทานธาตุมอนก่อนสู้บอส |
| R | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/HeraldOfAshSkill.webp) | Herald of Ash | เปิดค้างไว้ (ใช้ Spirit) ไม่ต้องกดซ้ำ |

### คอมโบเคลียร์ฝูง

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Infernal Cry** ก่อนถึงฝูง | Empower การตีถัดไป + มอนในวงจะระเบิดไฟตอนตาย |
| 2 | **Rolling Slam** ใส่กลางฝูง | ทุบครั้งแรก มอนกระเด็นและแถบมึนขึ้น |
| 3 | ทุบครั้งแรกจบ → **Boneshatter** ทันที | ตัดการทุบครั้งที่ 2 ทิ้ง (เร็วกว่า) · ตีมอนที่มี**ลูกกลมสีขาว** → Heavy Stun → **คลื่นระเบิดทั้งวง** |
| 4 | ได้ Endurance Charge → **Infernal Cry** อีกรอบ | ข้าม cooldown ได้เลย Empower ใหม่ทันที |
| 5 | วนขั้น 2–4 | ฝูงใหญ่ใช้ **Intimidate** แทรก → ตีโดนแล้วปล่อยคลื่นกระแทกเพิ่ม |

### คอมโบสู้บอส / rare

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Frost Bomb** ใต้ตัวบอส | ลูกน้ำแข็งเต้นเป็นจังหวะ ติด Elemental Exposure → ดาเมจไฟของเราเข้ามากขึ้น |
| 2 | **Infernal Cry** → **Intimidate** | Empower 2 ชั้นก่อนตี |
| 3 | **Rolling Slam** 1–2 ครั้ง | ปั๊มแถบมึนบอส |
| 4 | บอสมีลูกกลมสีขาว → **Boneshatter** | Heavy Stun บอส ยืนนิ่ง + ได้ Endurance Charge หลายลูก |
| 5 | ระหว่างบอสมึน → **Mace Strike** รัวๆ | ดาเมจเต็มที่ตอนบอสตีกลับไม่ได้ (Smash ให้ +40% กับมอนที่มึนหนัก) |
| 6 | ใช้ Endurance Charge กด Warcry ใหม่ แล้ววนขั้น 3–5 | |

> [!warning] Rolling Slam ต้องเลเวล 1
> แรงเกินจะทำมอนมึนหนักเอง Boneshatter เลยไม่ระเบิด (ไกด์บอก) · ใส่ **Brink I** ถ้ายังติดปัญหานี้

---

## 2️⃣ Lv 14–21 — ได้ Perfect Strike (ปลาย Act 1 ถึง Act 2)

### ปุ่มที่เปลี่ยน

| ปุ่ม | รูป | สกิล | ทำแล้วได้อะไร |
|---|---|---|---|
| เมาส์กลาง | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BrutePerfectStrike.webp) | Perfect Strike (แทน Mace Strike) | ดาเมจบอสหลัก **กดค้าง ปล่อยตรงจังหวะ** |
| Q / W | | Infernal Cry / Intimidate + **Raging Cry** | ตะโกนแล้ว**ได้ Rage** → ดาเมจเพิ่ม |
| T | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/ShadowDarkWhispers.webp) | Whispers of the Damned (ถ้ามี Dagger) | Empower ให้ตีติดดาเมจเคออสเพิ่ม |

### คอมโบเคลียร์ฝูง

เหมือนช่วงที่ 1 ทุกอย่าง: **Infernal Cry → Rolling Slam → Boneshatter → Infernal Cry (ใช้ Endurance Charge)** · ตอนนี้ตะโกนแล้วได้ Rage ด้วย ยิ่งตะโกนบ่อยยิ่งแรง

### คอมโบสู้บอส

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Frost Bomb** ใต้บอส | ลดค่าต้านทานไฟ → Perfect Strike (ดาเมจไฟ) แรงขึ้น |
| 2 | **Infernal Cry** (+ Intimidate / Whispers) | Empower + ได้ Rage |
| 3 | **Rolling Slam** → บอสมีลูกกลมสีขาว → **Boneshatter** | Heavy Stun บอส ได้ช่วงตีฟรี + Endurance Charge |
| 4 | ระหว่างบอสมึน → **กดค้าง Perfect Strike** แล้ว**ปล่อยตอนอาวุธแวบสว่าง** | **คลื่นไฟแรงที่สุดของช่วงนี้** · Window of Opportunity ทำให้ตรงจังหวะแรงขึ้นอีก |
| 5 | Endurance Charge → Warcry ใหม่ แล้ววนขั้น 3–4 | |

> [!tip] กด Perfect Strike ไม่ทันจังหวะ
> ระหว่างชาร์จเดินได้ (สกิลใช้ขณะเคลื่อนที่ได้) ไม่ต้องยืนนิ่ง · ถ้าพลาดบ่อย เปลี่ยน Window of Opportunity I เป็น Fire Attunement หรือ Rapid Attacks I (ตามไกด์)

---

## 3️⃣ ⭐ Lv 22 — เปลี่ยนเป็น Shield Wall (คทามือเดียว + โล่)

### ปุ่มแนะนำ

| ปุ่ม | รูป | สกิล | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|
| เมาส์ซ้าย | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShieldWall.webp) | **Shield Wall** | 1 | สร้างกำแพง ปุ่มหลักที่กดรัวที่สุด |
| เมาส์ขวา | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShieldCharge.webp) | Shield Charge (กดค้าง) | 1 | พุ่งชนฝูง **ทำกำแพงแตก** + บล็อกทุกการโจมตีระหว่างพุ่ง |
| เมาส์กลาง | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteLeapSlam.webp) | Leap Slam | 1 | เดินทาง + เป็น Slam **ทำกำแพงแตก**ได้ |
| Q | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteInfernalCry.webp) | Infernal Cry | 2 | ทำกำแพงแตก + Empower + Rage |
| W | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/DuelistInsultingCry.webp) | Intimidate | 2 | ทำกำแพงแตก + Empower คลื่นกระแทก |
| E | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShockwaveTotem.webp) | Shockwave Totem | 1 | วางข้างบอส ทุบพื้นซ้ำๆ |
| T | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/ShadowDarkWhispers.webp) | Whispers of the Damned | 2 | ทำกำแพงแตก + ดาเมจเคออส (ถ้ามี Dagger) |
| R | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/HeraldOfAshSkill.webp) | Herald of Ash | — | เปิดค้าง |

### คอมโบเคลียร์ฝูง — "วาง แล้วทำให้แตก"

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shield Wall** หันหน้าเข้าฝูง | กำแพงขึ้นเป็นแนว มอนวิ่งมาตีกำแพงแทนเรา |
| 2 | **Infernal Cry** | **กำแพงทั้งหมดแตกและระเบิด** + Empower การตีถัดไป + มอนในวงระเบิดไฟตอนตาย |
| 3 | **Shield Wall** อีกครั้ง | ครั้งนี้ถูก Empower (แรงขึ้น) |
| 4 | **Shield Charge** พุ่งเข้าฝูง | กำแพงแตกอีกรอบ + ไปถึงฝูงถัดไปทันที |
| 5 | วน 1 → 4 · Warcry ติด cooldown ก็ใช้ Shield Charge หรือ Leap Slam ทำให้แตกแทน | |

### คอมโบสู้บอส (ตามไกด์)

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shockwave Totem** ติดตัวบอส | โทเท็มทุบพื้นซ้ำๆ ช่วยตีบอส + ตามไกด์ช่วยให้กำแพงแตกต่อเนื่อง |
| 2 | **Infernal Cry** (+ Intimidate) | Empower + Rage |
| 3 | **Shield Wall รัวๆ** ใส่บอส | ดาเมจหลัก · กำแพงขวางบอสด้วย |
| 4 | Warcry กลับมาแล้ว → กดใหม่ | กำแพงที่ค้างอยู่แตกพร้อมกัน + Empower ใหม่ |
| 5 | โทเท็มหาย → วางใหม่ แล้ววนซ้ำ | |

> [!note] ไม่มี Boneshatter แล้ว
> ช่วงนี้จะได้ Endurance Charge น้อยลง Warcry เลยพึ่ง cooldown เป็นหลัก ใช้ Shield Charge / Leap Slam ทำกำแพงแตกระหว่างรอ

---

## 4️⃣ Act 3 — + Fortifying Cry · Attrition

### ปุ่มที่เพิ่ม

| ปุ่ม | รูป | สกิล | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|
| W (แทน Intimidate) | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/WarriorShieldingCry.webp) | **Fortifying Cry** | 2 | ทำกำแพงแตก + **Guard** ซับดาเมจ + Shield Wave ตอนตีด้วยโล่ครั้งถัดๆ ไป |
| Ctrl+R | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/AttritionSkill.webp) | Attrition | — | เปิดค้าง ยิ่งสู้ rare/บอสนานยิ่งแรง |

### คอมโบเคลียร์ฝูง

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shield Wall** | วางกำแพง |
| 2 | **Fortifying Cry** | กำแพงแตก + Guard + เตรียม Shield Wave |
| 3 | **Shield Wall** | เป็นการตีด้วยโล่ → **ปล่อย Shield Wave** เพิ่มอีกชั้น |
| 4 | **Infernal Cry** | กำแพงชุดใหม่แตก + Empower |
| 5 | **Shield Charge** เข้าฝูงถัดไป | ตีด้วยโล่ (Shield Wave อีกรอบถ้ายังเหลือ) + ทำกำแพงแตก |

### คอมโบสู้บอส (ตามไกด์)

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shockwave Totem** | ดาเมจเสริม + Font of Mana ช่วยเติมมานา |
| 2 | **Infernal Cry** | Empower + Rage |
| 3 | **Fortifying Cry** | Guard กันดาเมจก้อนใหญ่ของบอส + Shield Wave |
| 4 | **Shield Wall รัวๆ** | ทุกครั้งที่โดนบอส ปล่อย Shield Wave ด้วย |
| 5 | Warcry ตัวไหนกลับมาก่อนกดตัวนั้น → วนซ้ำ | กำแพงแตกทุกครั้งที่ตะโกน |

> [!tip] Attrition
> ยืนสู้ rare/บอสตัวเดิมต่อเนื่อง ดาเมจจะไต่ขึ้นเอง และสุดท้ายได้ Culling Strike · อย่าวิ่งหนีออกนอกจอนาน

---

## 5️⃣ Act 4 — + Enraged Warcry (Fortifying Cry ไม่ติด cooldown)

Fortifying Cry ใส่ **Enraged Warcry I** → จ่าย Rage แทนรอ cooldown · Rage ได้จาก **Raging Cry** บน Infernal Cry / Whispers

### คอมโบเคลียร์ฝูง

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Infernal Cry** ก่อนเข้าฝูง | **เติม Rage** + Empower |
| 2 | **Shield Wall** | วางกำแพง |
| 3 | **Fortifying Cry** | กำแพงแตก (จ่าย Rage ถ้าติด cooldown) |
| 4 | วน **Shield Wall → Fortifying Cry** จน Rage ต่ำ | กำแพงแตกถี่มาก เคลียร์ไว |
| 5 | Rage หมด → **Shield Charge** ไปฝูงถัดไป แล้วกลับขั้น 1 | |

### คอมโบสู้บอส

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shockwave Totem** | |
| 2 | **Infernal Cry** | Rage + Empower |
| 3 | **Shield Wall ×2–3** → **Fortifying Cry** | กำแพงที่วางไว้แตกพร้อมกัน + Shield Wave |
| 4 | วนขั้น 3 · ใช้ Rage จ่าย Fortifying Cry | ไกด์บอกว่าสู้บอสแล้ว **Rage เต็มตลอด** กดได้เรื่อยๆ |
| 5 | Infernal Cry กลับมา → กด เติม Rage | |

> [!warning] Enraged Warcry ใส่คู่กับ Raging Cry ในสกิลเดียวกันไม่ได้ใน 1.0 · Raging Cry ไว้ที่ Infernal Cry, Enraged Warcry ไว้ที่ Fortifying Cry

---

## 6️⃣ Act 5–6 — + Sunder · Scavenged Plating · Rage III

### ปุ่มที่เพิ่ม

| ปุ่ม | รูป | สกิล | ทำแล้วได้อะไร |
|---|---|---|---|
| E หรือ Ctrl+Q | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteSunder.webp) | **Sunder** | ตีบอสที่เกราะแตกหมด → Sundered Armour |
| Ctrl+R | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteScavengedPlating.webp) | Scavenged Plating | เปิดค้าง · ทำลายเกราะมอนหมด → ได้เกราะ + Thorns |
| เมาส์ขวา | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShieldCharge.webp) | Shield Charge + **Rage III** | พุ่งชนแล้ว**ได้ Rage** → จ่าย Fortifying Cry ต่อ |

### คอมโบเคลียร์ฝูง

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shield Charge** เข้าฝูง | ได้ Rage + ทำกำแพงเก่าแตก |
| 2 | **Shield Wall** | วางกำแพง |
| 3 | **Fortifying Cry** (จ่าย Rage) | กำแพงแตก + Guard |
| 4 | ฝูงใหญ่/rare → **Infernal Cry** เพิ่ม | มอนตายระเบิดไฟต่อกัน |
| 5 | วนขั้น 1 | ยิ่งพุ่งบ่อย Rage ยิ่งเต็ม |

### คอมโบสู้บอส (ตามไกด์ ครบทุกขั้น)

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shockwave Totem** | |
| 2 | **Infernal Cry** → **Fortifying Cry** | Empower + Rage + Guard + Shield Wave |
| 3 | **Shield Wall รัวๆ** | ดาเมจหลัก + ทำลายเกราะบอสไปเรื่อยๆ |
| 4 | บอสขึ้นสถานะ**เกราะแตกหมด (Fully Broken Armour)** → **Sunder** | บอสติด **Sundered Armour** รับดาเมจกายภาพเพิ่มอีกชั้น · Scavenged Plating ได้ 10 สแต็กจากบอส |
| 5 | กลับไป Shield Wall · Warcry กลับมาก็กด → วนซ้ำ | |

> [!note] ทำลายเกราะได้จากไหน
> ช่วงนี้มีแค่จากพาสซีฟ (Reverberating Impact) ถ้าบอสเกราะไม่แตกหมด ใช้ Sunder เป็นดาเมจเสริมไปก่อน · ช่วงแมพจะหาคทาที่มี mod ทำลายเกราะ (ไกด์บอกว่า Mark for Death ทำลายเกราะไม่ได้แล้วใน 1.0)

---

## 7️⃣ Maps — Ahn's Citadel + Kaom's Madness

Shield Wall ใส่ **Ahn's Citadel** (กำแพงขึ้นตามรอยแยกแทนเส้นตรง) + **Kaom's Madness** (รอยแยกเพิ่มหลายเส้น) → กำแพงกระจายทั่วจอ

### คอมโบเคลียร์แมพ (ตามไกด์)

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shield Wall** 1 ครั้งใส่ฝูง | รอยแยกหลายเส้น กำแพงขึ้นกระจายทั่วฝูง |
| 2 | **Shield Charge** ทะลุเข้าไป | **กำแพงทั้งจอแตกพร้อมกัน** + ได้ Rage |
| 3 | วนขั้น 1–2 ไปเรื่อยๆ | ไกด์: **ยิ่งใช้ Shield Charge บ่อย ยิ่งเคลียร์แมพเร็ว** |
| เสริม | rare / ฝูงหนา → **Fortifying Cry** หรือ **Infernal Cry** แทนขั้น 2 | ได้ Guard / ระเบิดไฟต่อ |

### คอมโบสู้บอส

เหมือนช่วงที่ 6: **Totem → Infernal Cry → Fortifying Cry → Shield Wall รัวๆ → เกราะแตกหมดแล้ว Sunder → วนซ้ำ**

| ทางเลือก | ทำแล้วได้อะไร |
|---|---|
| ก่อนเข้าห้องบอส สลับ **Close Combat II** เข้า Shield Wall (ไกด์แนะนำ) | ดาเมจบอสเพิ่มตอนยืนใกล้ · ตัวที่เอาออกเลือกตัวที่ช่วยเคลียร์ฝูง |
| มี Spirit เหลือ เปิด **Berserk** | Rage แรงขึ้น (แต่เสียเลือดตอนมี Rage) |

---

## 8️⃣ 🎯 เป้าหมาย — บิลด์ TheWizardxSeadubs

> [!caution] ส่วนนี้ผมต่อเองจากการเทียบบิลด์ ไม่ได้มาจากไกด์

- **Ferocious Roar** (ใส่ Talisman ชุดอาวุธ 2) ใส่ Infernal Cry ไว้ข้างใต้ → กด Ferocious Roar ครั้งเดียว **Infernal Cry ทำงานเอง** และแรง/วงใหญ่ขึ้น
- **Blood Magic:** สกิลกินเลือดแทนมานา → กด Shield Wall รัวๆ ต้องดูเลือดตัวเองด้วย

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shockwave Totem** | |
| 2 | **Ferocious Roar** (= Infernal Cry) | Empower + กำแพงแตก ปุ่มเดียว |
| 3 | **Fortifying Cry** | Guard + Shield Wave |
| 4 | **Shield Wall รัวๆ** | support ของเป้าหมายเน้นดาเมจต่อครั้ง (Heft · Close Combat II · Heavy Swing · Atalui's Bloodletting) |
| 5 | เกราะแตกหมด → **Sunder** → วนซ้ำ | |

---

## ❓ ยังไม่แน่ใจ / ต้องเช็กในเกม

- [ ] Shockwave Totem ทำให้กำแพงแตกเองไหม — คำอธิบาย Shield Wall บอกแค่ "Slam ของเรา" ทำให้แตก ไกด์ให้วาง Totem ก่อนกด Shield Wall รัวๆ เลยน่าจะแตก
- [ ] ตอนกด Warcry เกมสลับชุดอาวุธช้าจนคอมโบสะดุดไหม
- [ ] Shield Charge ได้ Shield Wave จาก Fortifying Cry ด้วยไหม (เป็นการโจมตีด้วยโล่ตามข้อมูลเกม)
- [ ] ช่วง Act 5–6 เกราะบอสแตกหมดได้จริงไหม ถ้ายังไม่มีคทาทำลายเกราะ

---

← [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-แผนเล่น-Lv1|แผนเล่นตั้งแต่ Lv 1]] · [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-ลำดับพาสซีฟ|ลำดับพาสซีฟ]] · [[10-Games/Path-of-Exile-2/00-Index|หน้าแรก PoE2]]
