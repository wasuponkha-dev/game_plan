---
type: build
game: "Path of Exile 2"
build_name: "Warbringer Shield Wall — แผนเล่นเทียบกับ Smith of Kitava"
active: false
version: "PoE2 1.0 · ลีก Conquerors of Wraeclast · ไกด์อัปเดต 2026-12-11 · ดึงข้อมูล 2026-12-16"
source: "Conquest Capped — PoE 2 Shield Wall Warbringer Build (1.0) + poe.ninja + PoB PoE2 v0.26.0"
tags: [build, poe2, warrior, warbringer, compare]
---

# ⚔️ Warbringer Shield Wall — แผนเล่นเทียบกับ Smith of Kitava

> [!info] ที่มาและความละเอียด
> - **ไกด์หลัก:** [Conquest Capped — PoE 2 Shield Wall Warbringer Build (1.0)](https://conquestcapped.com/guides/path-of-exile-2/shield-wall-warbringer-build/) อัปเดต 2026-12-11 · ไกด์นี้บอกสกิล วิธีกด ลำดับ Ascendancy รายชื่อ Notable และของ **แต่ไม่ได้แบ่ง support กับพาสซีฟทีละช่วงแบบไกด์ Smith of Kitava** ไฟล์นี้เลยละเอียดน้อยกว่าแผน SoK
> - **ตัวเลขคนเล่นและ support ยอดนิยม:** poe.ninja ตัวละคร Warbringer ที่ใช้ Shield Wall เลเวล 65 ขึ้นไป (ดึง 2026-12-16)
> - **ผลของ node และสกิล:** ข้อมูลต้นพาสซีฟและ gem ใน PoB
> - **แผน Smith of Kitava ที่ใช้เทียบ:** [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-แผนเล่น-Lv1|แผนเล่น SoK ตั้งแต่ Lv 1]]

> [!tip] ทั้งสองสายเริ่มเหมือนกัน
> Warbringer กับ Smith of Kitava เป็นคลาส **Warrior** ทั้งคู่ · Act 1 ถึง Lv 21 เล่นเหมือนกันได้ · **เลือก Ascendancy ตอนทำ Trial of the Sekhemas ครั้งแรก (~Lv 22)** ยังไม่ต้องตัดสินใจตอนนี้

---

## ⚖️ สรุปเทียบ — เลือกตัวไหนดี

| หัวข้อ | 🛡️ Smith of Kitava | ⚔️ Warbringer | ทำแล้วได้อะไร / ต่างกันยังไง |
|---|---|---|---|
| ระเบิดกำแพง | Warcry ติด cooldown → ต้องจ่าย **Rage** (Enraged Warcry) หรือ Endurance Charge | **Warcry ไม่ติด cooldown เลย** (Warcaller's Bellow) | Warbringer กดระเบิดกำแพงรัวได้ทันทีไม่ต้องจัดการ Rage · คอมโบง่ายกว่า |
| ทำลายเกราะบอส | ต้องหา**อาวุธที่มีออฟทำลายเกราะ** | **ได้ฟรีจาก Ascendancy** (Anvil's Weight 10% ของดาเมจ) | ไกด์บอกว่า 1.0 ถอดทำลายเกราะออกจากต้นพาสซีฟ → Warbringer ได้เปรียบตรงนี้ |
| ดาเมจบอส | Fully Broken Armour → รับดาเมจ**กายภาพ**เพิ่ม | Imploding Impacts → รับดาเมจ**ทุกชนิด**เพิ่ม + เกราะติดลบได้ | Warbringer ดาเมจบอสโตกว่า |
| ความถึก | **ถึกกว่ามาก** เกราะกันธาตุ (Flowing Metal) · กันเคออส · ไม่ติดไฟไหม้/พิษ/เลือดไหล | ถึกจากเกราะ + บล็อก + Guard · ต้องหาเกราะกันธาตุจากพาสซีฟ/ของเอง | SoK ยืนทุบได้มั่นใจกว่า |
| เสื้อเกราะ | **ต้องสีขาว (Normal) เท่านั้น** | ใส่ rare ได้ (poe.ninja: 87% ใส่ rare) | Warbringer หาออฟบนเสื้อได้ เช่น เกราะกันธาตุ พลังชีวิต |
| ค่าต้านทาน | Coal Stoker: ใส่ต้านทานไฟอย่างเดียวพอ | ต้องหาครบทุกธาตุเอง | SoK เหลือช่องใส่ Rarity มากกว่า |
| ตัวละครเลเวล 97–99 บน poe.ninja | TheWizardxSeadubs Lv 99: พลังชีวิต 3,420 · **eHP 80k** · DPS 230k | ตัวท็อป Lv 96–97: พลังชีวิตราว 1,900–3,100 · **eHP ส่วนใหญ่ 20k–45k** · DPS ราว 50k–290k | ตัวเลขจากหน้ารายชื่อ poe.ninja · eHP ของ SoK สูงกว่าเกือบ 2 เท่า DPS ใกล้เคียงกัน |
| คนเล่นในลีก | 1,759 คน (Shield Wall 44%) | 952 คน (Shield Wall 71%) | |
| แผนใน vault | ✅ ละเอียดครบ (พาสซีฟทีละแต้ม · คอมโบ · ออฟ) | ⚠️ ไฟล์นี้ (ละเอียดน้อยกว่า) | |

> [!question] สรุปสั้นๆ
> - **อยากยืนทุบ ตายยาก ไม่อยากคิดมาก** → Smith of Kitava
> - **อยากกดระเบิดกำแพงรัวๆ ดาเมจบอสแรง ใส่เสื้อ rare ได้** → Warbringer
> - ทั้งสองสายใช้สกิลชุดเดียวกันแทบทั้งหมด เปลี่ยนใจหลัง Lv 22 ได้ยาก (ต้องสร้างตัวใหม่) เลือกตอน Trial ครั้งแรกให้ดี

---

## 📈 ผังภาพรวม Warbringer

| # | ช่วง | รูป | เกิดอะไรขึ้น | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 1 | **Act 1–2**<br>Lv 1–21 | ![Rolling Slam\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteDoubleSlam.webp) ![Boneshatter\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteBoneshatter.webp) ![Earthquake\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteEarthquake.webp) ![Shockwave Totem\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShockwaveTotem.webp) | Rolling Slam + Boneshatter · ไกด์ Warbringer เพิ่ม **Earthquake + Shockwave Totem** | โทเท็มทุบพื้นขรุขระจาก Earthquake ดาเมจคูณหลายเท่า เล่นปลอดภัย |
| 2 | ⭐ **Lv 22**<br>Ascend 1 | ![Shield Wall\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShieldWall.webp) ![Answered Call\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerTotemsDefendedByAncestors.webp) | เปลี่ยนเป็น **Shield Wall** · Ascend 1: **Answered Call** | โทเท็มเพิ่ม 1 + วางโทเท็มแล้วได้วิญญาณบรรพบุรุษมาช่วยสู้ |
| 3 | **Act 3** | ![Fortifying Cry\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/WarriorShieldingCry.webp) ![Warcaller's Bellow\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerWarcryExplodesCorpses.webp) | ได้ Fortifying Cry → ล้าง Answered Call → **Warcaller's Bellow** | **Warcry ไม่ติด cooldown** ระเบิดกำแพงรัวๆ + ระเบิดศพ |
| 4 | **Ascend 3** | ![Anvil's Weight\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerBreakEnemyArmour.webp) | **Anvil's Weight** | ทุกการตี**ทำลายเกราะ** · Sunder ใช้ได้เต็มที่ |
| 5 | **Ascend 4** | ![Imploding Impacts\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerEnemyArmourBrokenBelowZero.webp) ![Sunder\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteSunder.webp) | **Imploding Impacts** | เกราะบอสติดลบได้ · เกราะแตกหมดแล้วรับดาเมจ**ทุกชนิด**เพิ่ม |
| 6 | **Maps / Endgame** | ![Renly's Training\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerBlockChance.webp) ![Ahn's Citadel\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageAhnChisel.webp) ![Kaom's Madness\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageKaom.webp) ![Thrillsteel\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Armours/Helmets/Uniques/thrillsteel.webp) | แต้มสุดท้าย: **Renly's Training** (ถ้าใช้ Thrillsteel) หรือ **Jade Heritage** · ใส่ Ahn's Citadel + Kaom's Madness | กำแพงขึ้นทั่วจอ · บล็อกสูงขึ้น หรือได้ Guard จาก Jade |

---

## 1️⃣ Act 1 ถึง Lv 21 — ใช้แผน SoK ได้เลย

**ใช้แผนเดิม:** [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-แผนเล่น-Lv1|แผนเล่น SoK]] ช่วง 1️⃣ และ 2️⃣ ได้ทั้งหมด (Rolling Slam + Boneshatter · Perfect Strike ตีบอส · เก็บ gem Shockwave Totem และ Shield Wall)

**ต่างกันตรงไหน:**

| เรื่อง | แผน SoK (Lundburgerr) | แผน Warbringer (Conquest Capped) | ทำแล้วได้อะไร |
|---|---|---|---|
| สกิลเสริมช่วงเก็บเวล | Perfect Strike ตีบอส | **Earthquake** (Act 1) + **Shockwave Totem** (gem Lv 6 อันแรก) | Earthquake ทิ้ง**พื้นขรุขระ (Jagged Ground)** โทเท็มทุบในนั้น**ดาเมจคูณหลายเท่า** · วางโทเท็มไว้ข้างหน้าก่อนเดินเข้าฝูง เล่นปลอดภัยกว่า |
| เสื้อขาว | ต้องเก็บไว้ใช้หลัง Ascend | **ไม่ต้องเก็บ** | ใส่เสื้อที่ดีที่สุดที่เจอได้เลย Bramblejack ใส่ต่อได้ถึงเจอเสื้อดีกว่า |

> [!warning] ไกด์ Warbringer เตือน
> - **อย่าทำให้ Earthquake ระเบิดเร็วขึ้น** — อยากให้พื้นขรุขระอยู่นานที่สุด โทเท็มจะได้ทุบในนั้นนาน
> - ไกด์บอกว่า Shockwave Totem ใช้มานาน้อยลง 70% ใน 1.0 → ตั้งโทเท็มได้ถูกมาก
> - ใช้ Armourer's Scrap กับของทั้งหมดช่วงแคมเปญ

---

## 2️⃣ ⭐ Lv 22 — เปลี่ยนเป็น Shield Wall + Ascend 1

### ต้องทำ

- [ ] ได้ gem Lv 7 (ฆ่า Jamanra ครั้งแรกที่ Halani Gates) → ตัด **Shield Wall**
- [ ] รีเซ็ตพาสซีฟสายอาวุธสองมือ (Singular Purpose) เหมือนแผน SoK
- [ ] คทามือเดียว + โล่ · ไกด์แนะนำ**ใช้ gold พนันโล่ที่เกราะสูงสุด**ตอนเปลี่ยนสาย
- [ ] Trial of the Sekhemas ครั้งแรก → เลือก **Warbringer** → **Answered Call**
- [ ] ใส่ Warcry ทุกตัวไว้**ชุดอาวุธ 2** ที่เหลือชุด 1 (เหมือน SoK)

### สกิลหลัก

| รูป | สกิล | หน้าที่ | ทำแล้วได้อะไร |
|---|---|---|---|
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShieldWall.webp) | **Shield Wall** | ดาเมจหลัก | วางกำแพง · ดาเมจมาจากเกราะบนโล่ |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/WarriorShieldingCry.webp) | **Fortifying Cry** | ระเบิดกำแพง | Guard + Shield Wave |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteInfernalCry.webp) | **Infernal Cry** | ระเบิดกำแพง | Empower + มอนตายระเบิดไฟ |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteSunder.webp) | **Sunder** | ปิดบอส | ตีบอสที่เกราะแตกหมด |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteLeapSlam.webp) ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/BruteShieldCharge.webp) | Leap Slam · Shield Charge | เคลื่อนที่ + ระเบิดกำแพง | |
| War Banner (ไม่มีรูป) | War Banner | บัฟ | วางธงเมื่อ Glory เต็ม → ดาเมจเพิ่ม |

> [!tip] ไกด์: อัปเลเวล gem ก่อน — Shield Wall · Fortifying Cry · Sunder
> มานาไม่พอ **อย่าอัป Leap Slam, Infernal Cry, Shield Charge** (เลเวลสูงกินมานามากขึ้น)

### Support ที่คน Warbringer Shield Wall ใช้ (poe.ninja)

ไกด์ Conquest Capped ไม่ได้บอก support รายช่วง ตารางนี้มาจากตัวละครจริงบน poe.ninja

| Support ใน Shield Wall | คนใช้ | ทำแล้วได้อะไร |
|---|---|---|
| Rapid Attacks II | 90% | วางกำแพงเร็วขึ้น |
| Heft | 65% | **ดาเมจกายภาพสูงสุดต่อครั้งเพิ่ม** |
| ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/RageforgedSupportGem.webp) Rageforged II | 44% | **จ่าย Rage เพื่อดาเมจเพิ่ม** · Warbringer ไม่ต้องใช้ Rage จ่าย cooldown เลยเอา Rage มาเพิ่มดาเมจแทน |
| ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageAhnChisel.webp) Ahn's Citadel | 42% | กำแพงขึ้นตามรอยแยก |
| ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageKaom.webp) Kaom's Madness | 34% | รอยแยกเพิ่มหลายเส้น |
| Heavy Swing | 31% | ดาเมจกายภาพเพิ่ม แลกความเร็ว |

**Support อื่นที่เกือบทุกคนใช้:** Raging Cry 97% (บน Warcry ให้ Rage) · Tireless 79% · Magnified Area II 85%
**Spirit:** Herald of Ash 85% · **Scavenged Plating 76%** (Warbringer ทำลายเกราะเก่ง ได้สแต็กบ่อย) · Berserk 35% · War Banner 34%
**Raise Shield** 99% — ยกโล่บล็อกเอง

---

## 3️⃣ คอมโบ (ตามไกด์)

**หลักเดียวกับ SoK:** Shield Wall สร้างรอยแยก · Warcry, Slam หรือ Shield Charge โดนแล้ว**ระเบิด** · ต่างกันที่ Warbringer **Warcry ไม่ติด cooldown** เลยไม่ต้องจัดการ Rage หรือ Endurance Charge

### เคลียร์ฝูง

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Shield Wall** | วางกำแพง/รอยแยก |
| 2 | **Fortifying Cry** หรือ **Infernal Cry** | กำแพงแตก · กดได้ทุกครั้ง ไม่รอ cooldown · ระเบิดศพรอบตัวด้วย (Warcaller's Bellow) |
| 3 | **Shield Charge** หรือ **Leap Slam** ไปฝูงถัดไป | กำแพงที่เหลือแตก |
| เสริม | ก่อนบอสเกิดหรือก่อนเปิด Essence → วาง Shield Wall ไว้ก่อน | ไกด์แนะนำ · มอนออกมาเจอรอยแยกเต็มพื้น |

### สู้บอส (ไกด์)

| ขั้น | กด | ทำแล้วได้อะไร |
|---|---|---|
| 1 | **Infernal Cry** | Empower + Rage |
| 2 | **Shield Wall** | |
| 3 | **Fortifying Cry** | กำแพงแตก + Guard + Shield Wave |
| 4 | **Shield Wall** | |
| 5 | สลับ Shield Wall กับ Warcry ไปเรื่อยๆ | ทุกการตีทำลายเกราะบอส (Anvil's Weight) |
| 6 | บอส**เกราะแตกหมด** → **Sunder** | เกราะติดลบได้ · บอสรับดาเมจทุกชนิดเพิ่ม (Imploding Impacts) |
| 7 | Glory เต็ม → **War Banner** | ดาเมจเพิ่ม |

**ต่างจาก SoK:** SoK เริ่มด้วยวาง Shockwave Totem และต้องจ่าย Rage ให้ Fortifying Cry · Warbringer ไม่ต้องวางโทเท็มในคอมโบบอสของไกด์ และกด Warcry ได้ทุกจังหวะ

---

## 👑 Ascendancy — ลำดับลงแต้ม (ไกด์)

| ลำดับ | รูป | Node | ผล (PoB) | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 1 (Trial แรก) | ![\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerTotemsDefendedByAncestors.webp) | **Answered Call** | โทเท็มสูงสุด +1 · วางโทเท็มแล้วทริกเกอร์ Ancestral Spirits | ใช้ช่วงเก็บเวลด้วยโทเท็ม · ❌ **ล้างทิ้งเมื่อได้ Fortifying Cry** |
| 2 | ![\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerWarcryExplodesCorpses.webp) | **Warcaller's Bellow** | Warcry ไม่ใช้ cooldown · Warcry ระเบิดศพ 25% ของเลือดศพ | **หัวใจของสายนี้** ระเบิดกำแพงไม่จำกัด |
| 3 | ![\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerBreakEnemyArmour.webp) | **Anvil's Weight** | ทำลายเกราะเท่ากับ 10% ของดาเมจ | ทำลายเกราะได้ฟรีจากทุกการตี |
| 4 | ![\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerEnemyArmourBrokenBelowZero.webp) | **Imploding Impacts** | Fully Broken Armour เพิ่มดาเมจทุกชนิดที่มอนรับจากการตี · ทำเกราะติดลบได้ | ดาเมจบอสแรงขึ้นมาก |
| สุดท้าย (ทางเลือก A) | ![\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerBlockChance.webp) | **Renly's Training** | โอกาสบล็อกพื้นฐาน 35% จากโล่ (แทนค่าบนโล่) | บล็อกบ่อยขึ้น · ไกด์ให้เลือกเมื่อใช้หมวก **Thrillsteel** · Lay Siege ได้ดาเมจจากบล็อกด้วย |
| สุดท้าย (ทางเลือก B) | ![\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Warbringer/WarbringerEncasedInJade.webp) | **Jade Heritage** | ได้สแต็ก Jade ทุกวินาที · ได้สกิล Encase in Jade (ใช้ Jade ทั้งหมดแลก Guard ตามพลังชีวิต) | กด Encase in Jade ตอนบอสจะปล่อยท่าใหญ่ → ได้โล่ซับดาเมจก้อนใหญ่ · ไกด์ให้เลือกเมื่อใช้หมวก **Constricting Command** |

> [!note] ใน 1 Trial ได้ 2 แต้ม และต้องเดินผ่าน node เล็กก่อนถึง Notable · ไกด์บอกแค่ Notable ที่ต้องได้ ไม่ได้บอกทาง node เล็ก ให้เลือกเส้นที่ถึง Notable ข้างบนก่อน

**ที่ไม่เลือก:** Wooden Wall (ให้โทเท็มรับดาเมจแทน 30%) กับ Turtle Charm (บล็อกได้ทุกดาเมจ แต่รับ 15%) — ไกด์ไม่ได้ใช้

---

## 🌳 พาสซีฟ — Notable ตามไกด์

ไกด์บอกแค่ Notable ที่ต้องเดินไปหา **ไม่ได้บอกลำดับทีละแต้ม** ลำดับในตารางเรียงตามที่ไกด์เขียน

| ช่วง | รูป | Notable | ผล (PoB) | ลงที่ | ทำแล้วได้อะไร |
|---|---|---|---|---|---|
| ก่อน Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/strongarm.webp) | Brutal | ดาเมจประชิด +16% · stun +10% · STR +10 | หลัก | **เหมือนแผน SoK** |
| ก่อน Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/PhysicalDamageOverTimeNotable.webp) | Smash | ดาเมจประชิด +20% · +40% กับมอนมึนหนัก | หลัก | เหมือนแผน SoK |
| ก่อน Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/2handeddamage.webp) | Singular Purpose | ดาเมจสองมือ +40% | หลัก | เหมือนแผน SoK · ล้างตอน Lv 22 |
| ก่อน Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/stun2h.webp) | Crushing Verdict | ดาเมจโจมตี +50% · ตีช้าลง 5% | หลัก | แผน SoK ลงตอน Lv 22 |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) | **Sturdy Metal** 🆕 | เกราะจากเสื้อ +80% | หลัก | **ไม่มีในแผน SoK** · Warbringer ใส่เสื้อ rare เกราะสูงได้ → ได้เกราะเยอะ |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) | Polished Iron | เกราะ +25% · stun threshold ตามเกราะบนของ | หลัก | ถึก + มึนยาก |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) | **Blade Catcher** 🆕 | ป้องกันคริด้วยเกราะ 200% · STR +15 | หลัก | **โดนคริไม่แรง** (SoK ได้จาก Ascendancy ในบิลด์เป้าหมาย) |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Reverberating Impact | วงโจมตี +12% | ชุด 1 | วงระเบิดกำแพงใหญ่ขึ้น |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/firedamagestr.webp) | Burning Strikes | ดาเมจกายภาพ 12% เป็นไฟเพิ่ม | ชุด 1 | ดาเมจไฟเสริม |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Admonisher | Warcry เร็วขึ้น 25% · cooldown เร็วขึ้น 25% | ชุด 2 | Warcry ออกไวขึ้น (cooldown ไม่มีผลหลังได้ Warcaller's Bellow) |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Vocal Empowerment | Warcry Empower เพิ่มอีก 1 ครั้ง | ชุด 2 | |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | **Escalation** 🆕 | Warcry เร็วขึ้น 25% · ดาเมจ +20% ต่อ Warcry คนละตัวที่ใช้ล่าสุด | ชุด 2 | **สลับ Infernal Cry กับ Fortifying Cry → ดาเมจ +40%** · เข้ากับ Warcry ไม่ติด cooldown |
| หลัง Lv 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Cacophony | ดาเมจ Warcry +40% · วง Warcry +25% | ชุด 2 | |
| Endgame (Thrillsteel) | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) | Tempered Defences | เกราะ +25% · เกราะ 15% กันธาตุ | หลัก | |
| Endgame (Thrillsteel) | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ElementalResistance2.webp) | **Knight of Tarcus** 🆕 | เกราะ 20% กันธาตุ · Presence +30% · Glory +15% | หลัก | เกราะกันธาตุ (แทน Flowing Metal ของ SoK) + War Banner ได้เร็วขึ้น |
| Endgame (Thrillsteel) | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/shieldblock.webp) | Lay Siege | ดาเมจ +1% ต่อบล็อก 1% | | คู่กับ Renly's Training |
| Endgame (Thrillsteel) | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ArmourBreak2BuffIcon.webp) | Pile On | ผล Fully Broken Armour +30% | ชุด 1 | ทวีคูณกับ Imploding Impacts |

ไกด์: ใส่ INT กับ DEX ให้พอใส่ gem และของ ที่เหลือลง **STR** (ได้พลังชีวิต)

---

## 🛡️ ของ (ไกด์)

| ช่อง | ออฟที่ต้องหา | ทำแล้วได้อะไร | ต่างจาก SoK |
|---|---|---|---|
| โล่ | **เกราะสูงที่สุด** · หลังจากนั้น "Armour applies to Elemental Damage" | ดาเมจหลัก + กันธาตุ | เหมือนกัน |
| อาวุธ · ถุงมือ · สร้อย | **+Lv Melee Skills** · ตีเร็ว · skill speed บนเครื่องประดับ | Shield Wall เลเวลสูง + เร็ว | อาวุธ**ไม่ต้องมีทำลายเกราะ** (Ascendancy ให้แล้ว) |
| เสื้อ | **rare** · พลังชีวิต · เกราะ · Armour applies to Elemental | ถึก | SoK ต้องเสื้อขาว |
| ชิ้นเกราะอื่น | พลังชีวิต · เกราะ · **ค่าต้านทานครบ 75% ทุกธาตุ** | | SoK ใส่ไฟอย่างเดียว (Coal Stoker) |
| แหวน | ดูดมานา 1 วง · ดูดเลือด 1 วง | แก้มานาไม่พอ | เหมือนกัน |
| รองเท้า | วิ่งเร็ว 35% (Endgame) | | |
| สร้อย (Endgame) | Spirit | เปิดบัฟได้เพิ่ม | |
| หมวก | **Thrillsteel** (skill speed 20% · วิ่งเร็ว 10% ตามไกด์) หรือ **Constricting Command** | | ไม่บังคับ unique |

> [!tip] คำค้นร้านค้าของไกด์ (วางในช่องค้นหาร้าน)
> `"ts: S|\d+% i.+mov|d Ph|ds .+Da|ll M|k Sp"` — หาช่อง socket · วิ่งเร็ว · ดาเมจกายภาพ · ดาเมจเพิ่ม · +Lv Melee · ตีเร็ว

---

## 🎁 ของรางวัลเควสต์ — ต่างจากแผน SoK

| Act | เควสต์ | ไกด์ SoK เลือก | ไกด์ Warbringer เลือก | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 2 | Valley of the Titans — Ancient Vows | Charm ชาร์จเร็ว 30% + ช่อง Charm | **เหมือนกัน** | |
| 3 | Venom Crypts — Venom Draught | Stun Threshold +25% | **เหมือนกัน** | |
| 4 | Whakapanu Island — Great White One | เกราะ 15% กันธาตุ (Rakiata's Lesson) | **Kaom's Lesson: เกราะ/Evasion/ES +30%** | Warbringer เอาเกราะเพิ่มตรงๆ · SoK เลือกเกราะกันธาตุ ไปซ้อนกับ Flowing Metal |
| 4 | Halls of the Dead — 3 Test | ต้านทาน +5% | **เหมือนกัน** | |
| 4 | Abandoned Prison — Goddess of Justice | ฟื้นเลือดจาก Flask +30% | **เหมือนกัน** | |

---

## ❓ ยังไม่แน่ใจ / ต้องเช็กในเกม

- [ ] ทาง node เล็กใน Ascendancy ของ Warbringer — ไกด์บอกแค่ Notable
- [ ] ลำดับ support ทีละช่วง — ไกด์ไม่มี ใช้ตาราง poe.ninja แทน
- [ ] ตัวเลข eHP/DPS บน poe.ninja เป็นค่าที่ poe.ninja คำนวณจากตัวละคร ไม่ได้เทียบด้วยของเท่ากัน
- [ ] Thrillsteel ในไกด์ Warbringer เขียนว่า skill speed 20% · วิ่งเร็ว 10% ส่วนข้อมูล PoB ของ Thrillsteel เขียนว่าให้ Onslaught — เช็กของจริงในเกม

---

← [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-แผนเล่น-Lv1|แผนเล่น Smith of Kitava]] · [[10-Games/Path-of-Exile-2/00-Index|หน้าแรก PoE2]]
