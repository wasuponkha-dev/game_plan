---
type: build
game: "Path of Exile 2"
build_name: "Smith of Kitava Shield Wall — แผนเล่นตั้งแต่ Lv 1"
active: true
version: "PoE2 1.0 · ลีก Conquerors of Wraeclast · ไกด์อัปเดต 2026-12-15 · ดึงข้อมูล 2026-12-16"
source: "Lundburgerr — [1.0] Shield Wall Smith Leaguestarter (Mobalytics)"
tags: [build, poe2, warrior, leveling]
---

# 🗺️ Smith of Kitava Shield Wall — แผนเล่นตั้งแต่ Lv 1

> [!abstract] อ่านก่อน
> **แนวคิด:** Shield Wall ใช้ได้ที่ **เลเวล 22** ก่อนหน้านั้นเก็บเวลด้วย **Rolling Slam + Boneshatter** ถือคทาสองมือ
> พอเลเวล 22 เปลี่ยนเป็นคทามือเดียว + โล่ แล้วใช้ Shield Wall ยาวไปจนท้ายเกม
> **เป้าปลายทาง:** [[10-Games/Path-of-Exile-2/05-Builds/Smith-of-Kitava-Shield-Wall|บิลด์ TheWizardxSeadubs Lv 98]]

> [!info] ที่มาและเวอร์ชัน
> - แผนเล่น สกิล ไอเทม และลำดับพาสซีฟ: ไกด์ [Lundburgerr — [1.0] Shield Wall Smith Leaguestarter](https://mobalytics.gg/poe-2/builds/warrior-league-start-lundburgerr) (Mobalytics อัปเดต 2026-12-15) ไกด์แบ่งเป็น 8 ช่วง ผมแปลและเรียงตามนั้น
> - ชื่อและค่าของพาสซีฟ: แปลงจากรหัส node ในไกด์ ด้วยข้อมูลต้นพาสซีฟของ PoB PoE2 v0.26.0 (tree 1_0)
> - ระดับ gem (Tier) และคำอธิบายสกิล/support ในคอลัมน์ "ทำแล้วได้อะไร": จากข้อมูล gem ใน PoB แปลและสรุปให้เข้ากับบิลด์นี้
> - รูปสกิล: ลิงก์ CDN ของ Mobalytics ถ้ารูปหายแปลว่าเว็บเปลี่ยนที่อยู่รูป
> - ไกด์อัปเดตบ่อยช่วงต้นลีก ถ้าเกมมีแพตช์ให้เปิดไกด์เช็กอีกครั้ง

> [!note] เรื่องสปอยล์
> โน้ตนี้มีชื่อโซนและชื่อบอส เพราะต้องใช้บอกว่าของอยู่ที่ไหน **ไม่มีเนื้อเรื่อง**

> [!tip] ศัพท์ที่เจอบ่อย
> - **Stun / Heavy Stun:** มอนสะสมแถบมึน เต็มแล้วมึนหนัก ยืนนิ่งรับดาเมจ · **Primed for Stun** = แถบใกล้เต็ม มีลูกกลมสีขาวบนตัว
> - **Empower:** Warcry ทำให้การโจมตีประชิดครั้งถัดๆ ไปแรงขึ้นหรือมีผลพิเศษ
> - **Rage:** แต้มที่ได้จากการตี เพิ่มดาเมจ ใช้จ่ายแทน cooldown ของ Warcry ได้ (ด้วย Enraged Warcry)
> - **Endurance Charge:** ได้จาก Boneshatter ทำ Heavy Stun ใช้ข้าม cooldown ของ Warcry ได้
> - **Armour Break / Fully Broken Armour:** ทำลายเกราะมอนจนหมด มอนจะรับดาเมจกายภาพมากขึ้น
> - **Spirit:** ค่าที่ใช้เปิดบัฟถาวร (Herald, Attrition ฯลฯ)

---

## 📈 ผังภาพรวมทั้งเกม

อ่านจากบนลงล่าง แต่ละแถวคือช่วงหนึ่งของเกม รูปคือสกิลหรือของใหม่ที่ได้ในช่วงนั้น

| #   | ช่วง                      | รูป                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | เกิดอะไรขึ้น                                                                                                                     | ทำแล้วได้อะไร                                                                                              |
| --- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 1   | **Act 1**<br>Lv 1–14      | ![Rolling Slam\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutedoubleslam.webp) ![Boneshatter\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteboneshatter.webp) ![Forge Maul\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Weapons/TwoHandWeapons/TwoHandMaces/Basetypes/2HMace03.webp)                                                                                                                                                                                                                                   | ถือคทาสองมือ ใช้ **Rolling Slam** ปั๊มแถบมึน แล้ว **Boneshatter** ตามเก็บ                                                        | มอนมึนหนักแล้วระเบิดเป็นวง เคลียร์ฝูงเร็ว ได้ Endurance Charge ไว้กด Warcry ซ้ำ                            |
| 2   | **จบ Act 1**<br>Lv 14     | ![Perfect Strike\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteperfectstrike.webp)                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | ⚠️ คุยกับ Leitis ได้ Skill Gem Lv 5 → ตัดเป็น **Perfect Strike**                                                                 | มี**สกิลตีบอส** กดค้างแล้วปล่อยตรงจังหวะ ได้คลื่นไฟแรงมาก                                                  |
| 3   | **Act 2**<br>Lv 14–21     | ![Studded Greatclub\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Weapons/TwoHandWeapons/TwoHandMaces/Basetypes/2HMace04.webp) ![Effigial Tower Shield\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Offhand/Shields/Tower05.webp) ![Shockwave Totem\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp)                                                                                                                                                                                         | ยังใช้คอมโบเดิม เปลี่ยนเป็นคทา Studded Greatclub · **ทำโล่เกราะสูงเตรียมไว้** · เก็บ gem Shockwave Totem กับ Shield Wall         | พอถึง Lv 22 มีของพร้อมเปลี่ยนสายทันที                                                                      |
| 4   | ⭐ **Lv 22**<br>จุดเปลี่ยน | ![Shield Wall\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) ![Flowing Metal\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus8.webp) ![Molten Symbol\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus9.webp)                                                                                                                                                            | รีเซ็ตพาสซีฟ · ถือคทามือเดียว + โล่ · ใช้ **Shield Wall** · **Ascend ครั้งที่ 1** (Flowing Metal + Molten Symbol)                | วางกำแพงแล้วใช้ Warcry ให้แตกระเบิด · **ดาเมจมาจากเกราะบนโล่** · เกราะกันธาตุได้ ตัวถึกขึ้นมาก             |
| 5   | **Act 3**                 | ![Fortifying Cry\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) ![Attrition\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/attritionskill.webp) ![Tantalum Alloy\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus1.webp)                                                                                                                                                                                                                    | ได้ **Fortifying Cry** กับ **Attrition** · Ascend ครั้งที่ 2 ไม่บังคับ                                                           | Warcry ตัวใหม่ให้ Guard ซับดาเมจ + Shield Wave · สู้บอสนานยิ่งแรง                                          |
| 6   | **Act 4**                 | ![Enraged Warcry\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/EnragedWarcrySupportGem.webp) ![Crucible Tower Shield\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Offhand/Shields/Tower09.webp)                                                                                                                                                                                                                                                                                                            | ใส่ **Enraged Warcry** ใน Fortifying Cry · ⚠️ Greater Jeweller's Orb ที่ Ngakanu · เปลี่ยนโล่                                    | Fortifying Cry **ใช้ Rage แทนรอ cooldown** กดระเบิดกำแพงได้รัวๆ                                            |
| 7   | **Act 5–6**               | ![Sunder\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutesunder.webp) ![Scavenged Plating\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutescavengedplating.webp)                                                                                                                                                                                                                                                                                                                                                                                | ได้ **Sunder** กับ **Scavenged Plating** · Shield Charge ได้ Rage จาก Rage III                                                   | บอสเกราะแตกหมดแล้วรับดาเมจกายภาพเพิ่มอีกชั้น · เราได้เกราะกับ Thorns เพิ่ม                                 |
| 8   | **Maps**                  | ![Coal Stoker\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaFireResistAppliesToColdLightning.webp) ![Ahn's Citadel\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageAhnChisel.webp) ![Kaom's Madness\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageKaom.webp) ![Thrillsteel\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Armours/Helmets/Uniques/thrillsteel.webp) | **Ascend ครั้งที่ 3** (Coal Stoker) · ใส่ Ahn's Citadel + Kaom's Madness · หา Thrillsteel                                        | ใส่ต้านทานไฟอย่างเดียวได้ครบ 3 ธาตุ เหลือช่องใส่ Rarity · **กำแพงขึ้นทั่วจอ** เคลียร์แมพด้วย Shield Charge |
| 9   | **Endgame**               | ![Dedication to Kitava\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus11.webp) ![Heatproofing\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus12.webp) ![Headhunter\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Belts/Uniques/headhunter.webp)                                                                                                                                 | **Ascend ครั้งที่ 4** · ใส่ Headhunter · โล่ Armour +140%                                                                        | เกราะกันเคออสได้ · ไม่ติดไฟไหม้ พิษ เลือดไหล · ฆ่า rare แล้วได้ mod ของมัน                                 |
| 10  | 🎯 **เป้าหมาย**           | ![Blood Magic\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/KeystoneBloodMagic.webp)                                                                                                                                                                                                                                                                                                                                                                                                                                                | เปลี่ยนเป็น[[10-Games/Path-of-Exile-2/05-Builds/Smith-of-Kitava-Shield-Wall\|บิลด์ TheWizardxSeadubs]] · Blood Magic · Mageblood | ไม่ต้องใช้มานา · เน้นดาเมจต่อครั้ง · ของแพงมาก ทำตอนท้ายเกม                                                |

รายละเอียดแต่ละช่วงอยู่ในหัวข้อ 1️⃣ ถึง 8️⃣ ด้านล่าง · คอมโบอยู่ใน [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-คอมโบสกิล|คอมโบสกิล]] · ของอยู่ใน [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-ออฟไอเทม|ออฟไอเทม]]

## 🖼️ สกิลทั้งหมดที่จะได้ใช้

| รูป | สกิล | Tier | ใช้ช่วง | ทำแล้วได้อะไร |
|---|---|---|---|---|
| ![Rolling Slam\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutedoubleslam.webp) | Rolling Slam | 1 | Act 1–2 | ทุบพื้นทำให้มอนมึนและกระเด็น แล้วกลิ้งไปทุบอีกรอบ → **ใช้ปั๊มแถบมึน** ให้ Boneshatter ตามเก็บ |
| ![Boneshatter\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteboneshatter.webp) | Boneshatter | 1 | Act 1–2 | ตีมอนที่ใกล้มึน → มึนหนัก + **ระเบิดเป็นคลื่นดาเมจแรงเป็นวง** + ได้ Endurance Charge |
| ![Mace Strike\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/onehandmacedefaultskill.webp) | Mace Strike | — | Act 1 | ตีปกติ ไว้ตีมอนตัวเดียวก่อนได้ Perfect Strike |
| ![Perfect Strike\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteperfectstrike.webp) | Perfect Strike | 5 | Lv 14–21 | กดค้างชาร์จไฟ ปล่อยตรงจังหวะ → **คลื่นไฟแรงมาก** ใช้ตีบอส |
| ![Frost Bomb\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/sorceressfrostbomb.webp) | Frost Bomb | 1 | Act 1–2 | วางลูกน้ำแข็งที่ติด **Elemental Exposure** (ลดค่าต้านทานธาตุมอน) → ดาเมจไฟของเราเข้ามากขึ้น |
| ![Infernal Cry\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | 3 | ตลอดเกม | Warcry → **Empower การตีประชิด** + มอนในวงตายแล้ว**ระเบิดไฟ**ใส่ตัวอื่น · หลัง Lv 22 ใช้**ทำให้ Shield Wall แตก**ด้วย |
| ![Herald of Ash\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | 4 | ตลอดเกม | บัฟถาวร (Spirit 30) ตีมอนตายเกินเลือด → **ระเบิดจุดไฟมอนรอบๆ** ช่วยเคลียร์ฝูง |
| ![Intimidate\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/duelistinsultingcry.webp) | Intimidate | 3 | Act 1–Maps | Warcry ข่มขู่มอนรอบตัว + Empower ให้การตีประชิด**ปล่อยคลื่นกระแทก**ตอนตีโดน |
| ![Whispers of the Damned\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | 5 | Act 2–Maps | Warcry เชื่อมมอนเข้าด้วยกัน ดาเมจเคออสตัวหนึ่งไหลไปตัวอื่น + Empower ให้**ตีติดดาเมจเคออสเพิ่ม** · **ต้องถือ Dagger** ไม่มีข้ามได้ |
| ![Shockwave Totem\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | 3 | Lv 22 เป็นต้นไป | วางโทเท็มที่ทุบพื้นรอบตัวซ้ำๆ → **ดาเมจบอสเพิ่ม** และ**ทุบกำแพงให้แตก** (เป็น Slam) |
| ![Shield Wall\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | **Shield Wall** ⭐ | 7 | Lv 22 เป็นต้นไป | ปักโล่สร้าง**กำแพงดิน** มอนตีกำแพงแทนเรา · พอใช้ Slam / Warcry / Shield Charge กำแพง**แตกและระเบิด**ทั้งหมด · ดาเมจขึ้นกับ**เกราะบนโล่** |
| ![Leap Slam\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteleapslam.webp) | Leap Slam | 7 | Lv 22 เป็นต้นไป | กระโดดไปทุบ ผลักมอนออก → **เคลื่อนที่เร็ว** (ไม่ใช้ก็ได้) |
| ![Shield Charge\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldcharge.webp) | Shield Charge | 3 | Lv 22 เป็นต้นไป | พุ่งชน **บล็อกทุกการโจมตีระหว่างพุ่ง** + ทำให้กำแพงแตก → ยิ่งใช้บ่อยยิ่งเคลียร์แมพเร็ว |
| ![Fortifying Cry\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry | 9 | Act 3 เป็นต้นไป | Warcry ให้ **Guard (โล่ซับดาเมจ)** + การโจมตีด้วยโล่ครั้งถัดไปปล่อย **Shield Wave** · ใช้ระเบิดกำแพง |
| ![Attrition\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/attritionskill.webp) | Attrition | 4 | Act 3 เป็นต้นไป | บัฟถาวร (Spirit 30) **ยิ่งสู้ rare/บอสนานยิ่งแรง** สู้นานพอได้ Culling Strike |
| War Banner (ไม่มีรูป) | War Banner | 4 | ทางเลือกแทน Attrition | ตีสะสม Glory เต็มแล้ววางธง → **ดาเมจ/ความเร็วตี/แม่นยำเพิ่ม** ต้องวางเอง |
| ![Sunder\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutesunder.webp) | Sunder | 9 | Act 5 เป็นต้นไป | ทุบเป็นรอยแยกยาว · ตีมอนที่เกราะแตกหมด → **Sundered Armour** มอนรับดาเมจกายภาพเพิ่มอีก |
| ![Scavenged Plating\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutescavengedplating.webp) | Scavenged Plating | 4 | Act 5 เป็นต้นไป | บัฟถาวร (Spirit 30) ทำลายเกราะมอนหมด → ได้**สแต็กเกราะ + Thorns** (บอสให้ 10 สแต็ก) |
| ![Berserk\|40](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/beserkskill.webp) | Berserk | 14 | Maps (Spirit เหลือ) | **Rage แรงขึ้น** แต่เสียเลือดตอน Rage ไม่ลด |

**Tier** คือเลเวลของ Uncut Skill Gem ที่ต้องใช้ตัดเป็น gem นั้น เช่น Shield Wall ต้องใช้ gem เลเวล 7

---

## 🌳 ลำดับอัปพาสซีฟ

> [!important] ลำดับกดทีละแต้ม (ทุก node รวม node เล็ก) อยู่อีกไฟล์
> ⭐ [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-ลำดับพาสซีฟ|ลำดับกดพาสซีฟทีละแต้ม]] — 149 แต้ม เรียงเลข #1 ถึง #149 มีรูป · ลงแต้มหลักหรือชุดอาวุธ · ผล · ทำแล้วได้อะไร · เลือก STR/DEX/INT ตรงไหน

สรุป Notable ที่ได้ในแต่ละช่วง:

| ช่วง | แต้ม # | Notable ที่ได้ (เรียงตามลำดับ) | ทำแล้วได้อะไร |
|---|---|---|---|
| Act 1 | 1–17 | ![Brutal\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/strongarm.webp) Brutal ➜ ![Smash\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/PhysicalDamageOverTimeNotable.webp) Smash ➜ ![Singular Purpose\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/2handeddamage.webp) Singular Purpose | ตีประชิดแรง + มอนมึนเร็ว ให้คอมโบ Boneshatter |
| Act 2 ก่อน Lv 22 | 18–24 | ![Burning Strikes\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/firedamagestr.webp) Burning Strikes ➜ ![Beef\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/plusstrength.webp) Beef | ดาเมจไฟเพิ่ม + STR |
| ⭐ Lv 22 | ❌ ล้าง 5 · 25–45 | ![Crushing Verdict\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/stun2h.webp) Crushing Verdict ➜ ![Admonisher\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Admonisher ➜ ![Blood Rush\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/attackspeed.webp) Blood Rush ➜ ![Reverberating Impact\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) Reverberating Impact ➜ ![Vocal Empowerment\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Vocal Empowerment | ดาเมจโจมตีก้อนใหญ่ + Warcry ไว/บ่อย สำหรับระเบิดกำแพง |
| Act 3 | 46–58 | ![Cacophony\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Cacophony ➜ ![Impact Force\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) Impact Force ➜ ![Impact Area\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) Impact Area | Warcry แรงขึ้น + วงระเบิดกำแพงใหญ่ขึ้น |
| Act 4 | 59–76 | ![Behemoth\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) Behemoth ➜ ![Nimble Strength\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/accuracystr.webp) Nimble Strength ➜ ![Lay Siege\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/shieldblock.webp) Lay Siege | วงใหญ่ + ตีไม่พลาด + ดาเมจจากบล็อกโล่ |
| Act 5–6 | 77–86 | ![Bolstering Yell\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Bolstering Yell ➜ ![Battle Trance\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Rage.webp) Battle Trance | ตีหลัง Warcry แรงขึ้น + Rage เยอะขึ้น |
| Maps | 87–132 | ![Unyielding\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ReducedSkillEffectDurationNode.webp) Unyielding ➜ ![Urgent Call\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Urgent Call ➜ ![Light on your Feet\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/legstrength.webp) Light on your Feet ➜ ![Authority\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) Authority ➜ ![Tempered Defences\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) Tempered Defences ➜ ![Polished Iron\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) Polished Iron ➜ ![Pile On\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ArmourBreak2BuffIcon.webp) Pile On ➜ ![Prism Guard\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ElementalResistance2.webp) Prism Guard ➜ ![Greatest Defence\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/shieldblock.webp) Greatest Defence ➜ ![Roaring Cries\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Roaring Cries ➜ ![Crushing Judgement\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) Crushing Judgement | สายเกราะถึกขึ้นมาก + ดาเมจจากเกราะโล่ + ทำลายเกราะบอส |
| Endgame | ❌ ล้าง 6 · 133–149 | ![Inherited Strength\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) Inherited Strength ➜ ![The Molten One's Gift\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ArmourBreak2BuffIcon.webp) The Molten One's Gift ➜ ![Devastation\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/Support/UpheavalSupport.webp) Devastation ➜ ![Ruination\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/Support/UpheavalSupport.webp) Ruination | ดาเมจกับมอนเกราะแตก + รอยแยกเยอะขึ้น (ใช้คู่ Kaom's Madness) |

> [!tip] ชุดอาวุธ (Weapon Set) มีแต้มพาสซีฟแยกอีกชุดละ 20 แต้ม
> - **ชุดอาวุธ 1** ใส่ node ตีและ Slam เช่น Crushing Verdict, Blood Rush, Impact Force, Impact Area, Authority, Pile On
> - **ชุดอาวุธ 2** ใส่ node Warcry เช่น Admonisher, Vocal Empowerment, Cacophony, Urgent Call, Roaring Cries
> - ไกด์ย้ำ: **ใส่ gem Warcry ไว้ที่ชุดอาวุธ 2** ที่เหลือไว้ชุด 1 ถือของชุดเดียวกันทั้งสองชุดได้ (คลิกขวาเลข II ในหน้าต่างไอเทม)
> - **ได้อะไร:** ตอนกด Warcry เกมสลับไปชุด 2 เอง → ได้โบนัส Warcry เต็มที่ ตอนตีสลับกลับชุด 1 → ได้โบนัสตีเต็มที่ เหมือนได้แต้มพาสซีฟเพิ่มฟรี

> [!note] Node "+5 to any Attribute"
> ต้องเลือกเองว่าจะเอา STR / DEX / INT ช่วงต้นไกด์เลือก INT กับ DEX บางจุดเพื่อให้พอใส่ support gem พอถึง Act 3 เป็นต้นไปเลือก STR เป็นหลัก
> ถ้าใส่ gem ไม่ได้เพราะค่าสเตตัสไม่ถึง ให้เลือกตัวที่ขาด

## 👑 ผังลำดับ Ascendancy

```mermaid
flowchart LR
    A0["Smith's Masterwork<br/>(ได้ฟรีตอนเลือกคลาส)"] --> A1["Ascend 1 · Act 2<br/>Flowing Metal<br/>Molten Symbol"]
    A1 --> A2["Ascend 2 · Act 3 (ไม่บังคับ)<br/>Tantalum Alloy<br/>Kitavan Engraving"]
    A2 --> A3["Ascend 3 · Maps<br/>Coal Stoker<br/>+ Fire Resistance"]
    A3 --> A4["Ascend 4 · Endgame<br/>Dedication to Kitava<br/>Heatproofing<br/>Tribute to Utula<br/>❌ ล้าง Tantalum Alloy"]
```

| รูป                                                                                                                                                                           | Node                 | ได้ตอน   | ผล                                                                 | ทำแล้วได้อะไร                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| ![Smith's Masterwork\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaCanOnlyWearNormalRarityBodyArmour.webp) | Smith's Masterwork   | เริ่มต้น | ใส่ได้แค่เสื้อเกราะธรรมดา (ขาว) · เกราะ +200 ต่อ Notable ที่ต่อกัน | เสื้อขาวไม่มี mod แต่จะได้ mod จาก Ascendancy แทน · ยิ่งลง Notable เยอะยิ่งได้เกราะเยอะ |
| ![Flowing Metal\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus8.webp)                     | Flowing Metal        | Ascend 1 | เกราะ +50% กันดาเมจธาตุ                                            | **เกราะกันไฟ น้ำแข็ง สายฟ้าได้ด้วย** ตัวถึกขึ้นมากทันที                                 |
| ![Molten Symbol\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus9.webp)                     | Molten Symbol        | Ascend 1 | ดาเมจกายภาพที่โดน 25% เปลี่ยนเป็นไฟ                                | ดาเมจที่โดนบางส่วนไปเจอค่าต้านทานไฟ 75% แทน → **รับดาเมจกายภาพน้อยลง**                  |
| ![Tantalum Alloy\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus1.webp)                    | Tantalum Alloy       | Ascend 2 | ค่าต้านทานไฟ +75%                                                  | **ต้านทานไฟเต็มทันที** ไม่ต้องหาจากของ                                                  |
| ![Kitavan Engraving\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus5.webp)                 | Kitavan Engraving    | Ascend 2 | พลังชีวิต +15%                                                     | เลือดเยอะขึ้น ตายยากขึ้น                                                                |
| ![Coal Stoker\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaFireResistAppliesToColdLightning.webp)         | Coal Stoker          | Ascend 3 | ค่าต้านทานไฟจากของ ได้ต้านทานน้ำแข็งและสายฟ้าด้วยครึ่งหนึ่ง        | ใส่แค่ต้านทานไฟ ก็ได้ครบ 3 ธาตุ → **ช่อง mod เหลือไปใส่ Rarity / พลังชีวิต**            |
| ![Dedication to Kitava\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus11.webp)             | Dedication to Kitava | Ascend 4 | เกราะ +100% กันดาเมจเคออส                                          | **เกราะกันเคออสได้ด้วย** ไม่ต้องหาต้านทานเคออสมาก                                       |
| ![Heatproofing\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus12.webp)                     | Heatproofing         | Ascend 4 | ไม่ติดสถานะที่ทำดาเมจต่อเนื่อง                                     | **ไม่ติดไฟไหม้ พิษ เลือดไหล** ตัดดาเมจที่เกราะกันไม่ได้                                 |
| ![Tribute to Utula\|36](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus6.webp)                  | Tribute to Utula     | Ascend 4 | Spirit +30%                                                        | เปิดบัฟถาวรได้เพิ่มอีกตัว                                                               |

> [!tip] ไกด์บอกว่า 3 ตัวที่แรงสุดช่วงต้นคือ Molten Symbol, Flowing Metal, Tantalum Alloy — **เลือก 2 ใน 3 ตัวไหนก็ได้** ตอน Ascend ครั้งแรก

---

## 1️⃣ Act 1 — Lv 1 ถึง 14

**เป้า:** ได้เลเวล 14 ก่อนสู้ Count Geonor (บอสท้าย Act 1)

### ต้องทำ

- [ ] ⚠️ ฆ่า Executioner แล้ว **คุยกับ Leitis** จะได้ Skill Gem เลเวล 5 ในเมือง → ตัดเป็น **Perfect Strike**
- [ ] หาคทาสองมือ **Forge Maul** (ไกด์ใช้ตัวที่มี +40% Physical Damage)
- [ ] เก็บ Normal Body Armour (เสื้อเกราะสีขาว) ที่ใส่ได้ทุกตัวเข้าคลัง จะต้องใช้หลัง Ascend
- [ ] เลเวล 14 ก่อนสู้ Count Geonor

### วิธีเล่น Rolling Slam + Boneshatter

1. กด **Rolling Slam** เข้าหามอน มันจะทุบ 2 ครั้ง
2. ทุบ**ครั้งแรก**เสร็จ ให้กด **Boneshatter** ทันที เพื่อตัดการทุบครั้งที่ 2
3. มอนที่มี **ลูกกลมสีขาวเรืองแสง** บนตัว คือใกล้มึนพอดี Boneshatter จะระเบิดเป็นคลื่นทำดาเมจรอบๆ
4. ระหว่างกลิ้ง ขยับเมาส์เปลี่ยนทิศได้ ใช้หลบตอนกลิ้งเข้าฝูงอันตราย

> [!warning] เก็บ Rolling Slam ไว้ที่ **เลเวล 1** ห้ามอัป
> ถ้าอัปแล้วมันแรงเกิน มอนจะมึนทันทีจาก Rolling Slam และ Boneshatter จะไม่ระเบิด ถ้าต้องอัปจริงๆ ให้เก็บ gem เลเวล 1 สำรองไว้

### สกิล

| รูป | สกิล | Support | ทำแล้วได้อะไร |
|---|---|---|---|
| ![Boneshatter\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteboneshatter.webp) | Boneshatter (Lv 3) | Impact Shockwave · Magnified Area I | ตัวเคลียร์ฝูงหลัก: ระเบิดคลื่นเมื่อทำมอนมึนหนัก + Aftershock เพิ่มอีกชั้น + วงใหญ่ขึ้น |
| ![Mace Strike\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/onehandmacedefaultskill.webp) | Mace Strike | Concentrated Area · Fire Attunement | ตีตัวเดียวแรงขึ้น + มีดาเมจไฟ ใช้ตีบอส/rare ก่อนได้ Perfect Strike |
| ![Rolling Slam\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutedoubleslam.webp) | Rolling Slam (**Lv 1**) | Rapid Attacks I · Brink I | กลิ้งเร็วขึ้น + ปั๊มแถบมึนเร็วแต่**ไม่ทำให้มึนเอง** → เปิดทางให้ Boneshatter ระเบิด |
| ![Frost Bomb\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/sorceressfrostbomb.webp) | Frost Bomb (Lv 1) | — | ลดค่าต้านทานธาตุมอน → ดาเมจไฟแรงขึ้น โดยเฉพาะตอนสู้บอส |
| ![Infernal Cry\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | Tireless | Empower การตี + มอนตายระเบิดไฟ · Tireless ทำให้ Empower อยู่ได้นานกว่าเดิม |
| ![Perfect Strike\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteperfectstrike.webp) | Perfect Strike (Lv 14) | Window of Opportunity I · Concentrated Area | **ดาเมจบอสหลัก** ปล่อยตรงจังหวะแรงมาก (แต่จังหวะแคบลง) + วงเล็กแต่แรงขึ้น |
| ![Herald of Ash\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | Magnified Area I | มอนตายเกินเลือดระเบิดจุดไฟ วงกว้างขึ้น → เคลียร์ฝูงต่อเนื่อง |
| ![Intimidate\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/duelistinsultingcry.webp) | Intimidate | Tireless | Empower ให้ตีแล้วปล่อยคลื่นกระแทก · Tireless ให้ใช้ Empower ได้หลายครั้งขึ้น |

### ลำดับตัด Support gem

| # | เจม | สกิล support | Support | ท่า | ใส่ที่ | ทำแล้วได้อะไร |
| ----- | -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------- | --- | ------------------------------------------------------------------------------------------------------------- |
| 1 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/ImpactShockwaveSupportGem.webp) | ![Impact Shockwave\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/impactshockwavesupport.webp) | Impact Shockwave | ![Boneshatter\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteboneshatter.webp) | Boneshatter | ตีจนมอนมึนหนัก → เกิด **Aftershock ดาเมจรอบๆ** อีกชั้น เคลียร์ฝูงแรงขึ้นมาก |
| 2 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/ConcentratedEffectSupportGem.webp) | ![Concentrated Area\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/concentratedeffectsupport.webp) | Concentrated Area | ![Mace Strike\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/onehandmacedefaultskill.webp) | Mace Strike | วงเล็กลง แต่**ดาเมจวงแรงขึ้น** เหมาะตีตัวเดียว |
| 3 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/AddedFireDamageSupportGem.webp) | ![Fire Attunement\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/addedfiredamagesupport.webp) | Fire Attunement | ![Mace Strike\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/onehandmacedefaultskill.webp) | Mace Strike | **ได้ดาเมจไฟเพิ่ม** (น้ำแข็ง/สายฟ้าลดลง ซึ่งบิลด์นี้ไม่ใช้) |
| 4 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/IncreasedAreaOfEffectSupportGem.webp) | ![Magnified Area I\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/increasedareaofeffectsupport.webp) | Magnified Area I | ![Boneshatter\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteboneshatter.webp) | Boneshatter | **วงระเบิดใหญ่ขึ้น** โดนมอนมากขึ้น |
| 5 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/TirelessSupportGem.webp) | ![Tireless\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/tirelesssupport.webp) | Tireless | ![Infernal Cry\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | การตีที่ถูก Empower มีโอกาส**ไม่กินจำนวน Empower** → ได้ผล Warcry หลายครั้งขึ้น |
| 6 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/WindowOfOpportunitySupportGem.webp) | ![Window of Opportunity I\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/windowofopportunitysupport.webp) | Window of Opportunity I | ![Perfect Strike\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteperfectstrike.webp) | Perfect Strike | ปล่อยตรงจังหวะ**แรงขึ้นมาก** แต่จังหวะกดแคบลง |
| 7 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/FasterAttackSupportGem.webp) | ![Rapid Attacks I\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/fasterattack.webp) | Rapid Attacks I | ![Rolling Slam\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutedoubleslam.webp) | Rolling Slam | **ตีเร็วขึ้น** กลิ้งเข้าฝูงไวขึ้น |
| 8 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/TirelessSupportGem.webp) | ![Tireless\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/tirelesssupport.webp) | Tireless | ![Whispers of the Damned\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | เหมือนข้อ 5 ใช้กับ Warcry ตัวนี้ |
| 9 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/IncreasedAreaOfEffectSupportGem.webp) | ![Magnified Area I\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/increasedareaofeffectsupport.webp) | Magnified Area I | ![Herald of Ash\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | **วงระเบิด Herald ใหญ่ขึ้น** |
| 10 | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/TirelessSupportGem.webp) | ![Tireless\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/tirelesssupport.webp) | Tireless | ![Intimidate\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/duelistinsultingcry.webp) | Intimidate | เหมือนข้อ 5 ใช้กับ Warcry ตัวนี้ |
| เสริม | ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/BrinkSupportGem.webp) | ![Brink I\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/brinksupport.webp) | Brink I | ![Rolling Slam\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutedoubleslam.webp) | Rolling Slam | แถบมึนขึ้นเร็ว แต่ Rolling Slam **ทำมึนหนักเองไม่ได้** → Boneshatter ได้ระเบิดแน่นอน ใส่เมื่อระเบิดไม่ค่อยติด |

- ได้ Perfect Strike แล้ว ย้าย **Concentrated Area** จาก Mace Strike ไปใส่ Perfect Strike
- ถ้ากด Perfect Strike ไม่ค่อยทันจังหวะ ใส่ Fire Attunement หรือ Rapid Attacks I แทน Window of Opportunity I หรือ Concentrated Area
- ตัด support ไปก่อนได้เลย ตอนเปลี่ยนเป็น Shield Wall เอา gem ที่ไม่ใช้ไปตัดใหม่ที่ **The Hooded One** ได้ (ใหม่ใน 1.0 เสีย gold)

### พาสซีฟ (17 node)

| ลำดับ | รูป | Notable | ผล | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 1 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/strongarm.webp) | Brutal | stun buildup +10% · ดาเมจประชิด +16% · STR +10 | ตีแรงขึ้น + มอนมึนเร็วขึ้น → Boneshatter ระเบิดบ่อยขึ้น |
| 2 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/PhysicalDamageOverTimeNotable.webp) | Smash | ดาเมจประชิด +20% · +40% กับมอนที่มึนหนัก | **แรงขึ้นมากตอนมอนมึน** ซึ่งเกิดบ่อยกับคอมโบนี้ |
| 3 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/2handeddamage.webp) | Singular Purpose | ดาเมจอาวุธสองมือ +40% · stun +20% · ตีช้าลง 5% | ดาเมจคทาสองมือแรงขึ้นช่วงเก็บเวล ⚠️ ล้างทิ้งตอนเลเวล 22 |

Node เล็ก: ดาเมจประชิด 10% ×4 · ดาเมจประชิด 8% ×4 · ดาเมจอาวุธสองมือ 10% ×4 · +5 attribute ×2

---

## 2️⃣ Act 2 ก่อน Lv 22

### ต้องทำ

- [ ] ซื้อ **Studded Greatclub** จากร้านในเมือง ใช้จนถึงเลเวล 22 (ร้านเปลี่ยนของทุกครั้งที่เลเวลอัป กลับเมืองเมื่อไหร่ให้เช็กร้าน)
- [ ] หาโล่ไว้รอ: ใช้ Orb of Transmutation + Orb of Augmentation กับโล่ที่เจอ เป้าคือ **Effigial Tower Shield** สีฟ้า (magic) ที่มี **+เกราะแบบตัวเลข (flat armour) สูง**
- [ ] ⚠️ **Valley of the Titans:** ได้ **Lesser Essence of Enhancement** แน่นอน → ใช้กับโล่
- [ ] ⚠️ **Valley of the Titans (Abyss):** ได้ **Gnawed Rib** แน่นอน → ใช้กับโล่ แล้วไปเปิด mod ที่ **Well of Souls** (ทางผ่าน Mastodon Badlands → Lightless Passage)
- [ ] ⚠️ **บอส Mawdun Mines:** ได้ Skill Gem เลเวล 6 → ตัดเป็น **Shockwave Totem** เก็บไว้ (ยังไม่ใช้จนกว่าได้ Shield Wall)
- [ ] ⚠️ **ฆ่า Jamanra ครั้งแรกที่ Halani Gates:** ได้ Skill Gem เลเวล 7 อันแรก → ตัดเป็น **Shield Wall**
- [ ] ข้าม **Balbala** ใน Traitor's Passage ไปก่อน ตีด้วย Perfect Strike ยากและไม่คุ้ม เดี๋ยวได้ Barya ทางอื่น
- [ ] ใช้ Armourer's Scrap ทั้งหมดกับโล่
- [ ] เก็บ Normal Body Armour ต่อ

### สกิลที่เปลี่ยน

| รูป | สกิล | Support | ทำแล้วได้อะไร |
| --- | --- | --- | --- |
|  | Rolling Slam | Brink I · Rapid Attacks I | เหมือนเดิม ปั๊มแถบมึนให้ Boneshatter |
|  | Boneshatter | Impact Shockwave · Magnified Area I | เหมือนเดิม ตัวเคลียร์ฝูง |
|  | Infernal Cry | Tireless · **Raging Cry** | ใช้ Warcry แล้ว**ได้ Rage** ตามจำนวน/ความแรงของมอนรอบตัว → ดาเมจเพิ่ม |
|  | Perfect Strike | Window of Opportunity I · Concentrated Area | เหมือนเดิม ตีบอส |
|  | Herald of Ash | Magnified Area I | เหมือนเดิม |
| ![\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | Urgent Totems I | เตรียมไว้ใช้หลัง Lv 22 · **วางโทเท็มเร็วขึ้นมาก** |
|  | Intimidate | Tireless · Raging Cry | Empower + ได้ Rage |
| ![\|28](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | Tireless · Raging Cry | ดาเมจเคออสเพิ่ม + ได้ Rage (ต้องมี Dagger) |

### ลำดับตัด Support Tier 2

| # | เจม | สกิล support | Support | ท่า | ใส่ที่ | ทำแล้วได้อะไร |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/RagingCrySupportGem.webp) | ![Raging Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/ragingcrysupport.webp) | Raging Cry | ![Infernal Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | Warcry ให้ Rage → ดาเมจเพิ่ม และใช้กับ Enraged Warcry ทีหลัง |
| 2 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/TotemPlacementSpeedSupportGem.webp) | ![Urgent Totems I\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/totemplacementspeedsupport.webp) | Urgent Totems I | ![Shockwave Totem\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | วางโทเท็มเร็วขึ้นมาก ไม่ต้องยืนนิ่งนานตอนสู้บอส |
| 3 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/RagingCrySupportGem.webp) | ![Raging Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/ragingcrysupport.webp) | Raging Cry | ![Fortifying Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry (Act 3) | เตรียมไว้ก่อน |
| เสริม | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/MoreTotemLifeSupportGem.webp) | ![Hardy Totems I\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/moretotemlifesupport.webp) | Hardy Totems I | ![Shockwave Totem\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | โทเท็มเลือดเยอะขึ้น ไม่แตกง่ายตอนสู้บอส |

> [!warning] Enraged Warcry II กับ Raging Cry ใส่สกิลเดียวกันไม่ได้แล้วใน 1.0

### พาสซีฟ (+7 node รวม 24)

| ลำดับ | รูป | Notable | ผล | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 4 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/firedamagestr.webp) | Burning Strikes | ได้ดาเมจกายภาพ 12% เป็นไฟเพิ่ม | ดาเมจเพิ่มเป็นไฟ ทำให้ Herald of Ash และ Frost Bomb เข้ากันดีขึ้น |
| 5 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/plusstrength.webp) | Beef | STR +25 | STR พอใส่ gem และของ · STR เพิ่มพลังชีวิตด้วย |

Node เล็ก: ดาเมจกับมอนที่ติดไฟ 14% ×2 · STR +8 · +5 attribute ×2

---

## 3️⃣ ⭐ Lv 22 — เปลี่ยนเป็น Shield Wall + Ascend ครั้งแรก

### ต้องทำ (ตามลำดับ)

1. [ ] กลับเมือง ไปหา **The Hooded One** รีเซ็ตพาสซีฟ:
   - ล้าง **Singular Purpose** และ node ดาเมจอาวุธสองมือทั้งหมด (ไม่ใช้สองมือแล้ว)
2. [ ] ตัด gem ที่ไม่ใช้ใหม่ที่ The Hooded One: Window of Opportunity I · Impact Shockwave · Brink I · Boneshatter · Perfect Strike → เป็น gem ที่ยังขาด
3. [ ] เปลี่ยนอาวุธเป็น **คทามือเดียว + Tower Shield**
4. [ ] จัด gem ตามตารางด้านล่าง: **Warcry ไว้ชุดอาวุธ 2** ที่เหลือชุดอาวุธ 1
5. [ ] ⚠️ **Deshar:** มีพื้นที่ที่มีมอน rare 2 ตัว ฆ่าแล้วได้ **Barya** แน่นอน
6. [ ] ทำ **Trial of the Sekhemas** (ใช้ Barya) → **Ascend ครั้งที่ 1:** Flowing Metal + Molten Symbol
7. [ ] หลัง Ascend ใส่ **Normal Body Armour** ที่เก็บไว้ (Smith of Kitava ใส่เสื้อสีอื่นไม่ได้)
8. [ ] ⚠️ Act 2 น่าจะมี **Lesser Jeweller's Orb** แน่นอนจากกลไกลีก — ไกด์บอกว่าลีกก่อนๆ เจอที่ Buried Shrines หรือ Mastodon Badlands **ยังไม่ยืนยันใน 1.0** → ใช้กับ Shield Wall (เพิ่มช่อง support)

> [!important] ดาเมจ Shield Wall ขึ้นกับ **ค่าเกราะบนโล่**
> ตั้งแต่ตอนนี้ mod ที่สำคัญที่สุดคือเกราะบนโล่ อาวุธแทบไม่สำคัญ ช่วงแคมเปญหาแค่ **+Lv Melee Skills**
> โล่ที่ดีตอนนี้: **เกราะ 150 ขึ้นไป** · Effigial Tower Shield ร้านจะขายตอนเลเวล 21 ขึ้นไป

### ไอเทมตัวอย่างในไกด์

| ช่อง | ของ | mod | ทำแล้วได้อะไร |
|---|---|---|---|
| อาวุธ | Warpick (คทามือเดียว) | +1 Lv Melee Skills | Shield Wall เลเวลสูงขึ้น 1 → ดาเมจเพิ่ม · ตัวอาวุธเองไม่สำคัญ |
| โล่ | Effigial Tower Shield | +57 Armour | **ดาเมจ Shield Wall มาจากตรงนี้** + ถึกขึ้น |
| ถุงมือ | Riveted Mitts | +1 Lv Melee Skills · ตีเร็ว 5% · ดาเมจสายฟ้า | Shield Wall เลเวลขึ้นอีก 1 + วางกำแพงเร็วขึ้น |
| แหวน | Ruby Ring | ดาเมจสายฟ้ากับการโจมตี | ดาเมจเสริมเล็กน้อย |
| เสื้อ | Iron Cuirass (สีขาว) | — | ต้องเป็นเสื้อขาวตาม Ascendancy · ได้ mod จาก Ascendancy แทน |

### สกิล

| รูป | สกิล | Support | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | **Shield Wall** | Rapid Attacks I · Magnified Area I · Fire Attunement | 1 | วางกำแพงเร็วขึ้น · ระเบิดวงใหญ่ขึ้น · มีดาเมจไฟเพิ่ม → **ตัวทำดาเมจหลัก** |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | Tireless · Raging Cry | 2 | **ระเบิดกำแพง** + Empower + ได้ Rage |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | Urgent Totems I · Hardy Totems I | 1 | วางเร็ว เลือดเยอะ ทุบพื้นซ้ำๆ → **ดาเมจบอสเพิ่ม + ระเบิดกำแพงให้เอง** |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteleapslam.webp) | Leap Slam | Rapid Attacks I | 1 | เคลื่อนที่เร็ว + เป็น Slam ใช้ระเบิดกำแพงได้ |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | Magnified Area I | — | มอนตายระเบิดจุดไฟต่อ |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldcharge.webp) | Shield Charge | Rapid Attacks I | 1 | พุ่งชนเร็วขึ้น · **ระเบิดกำแพง** + บล็อกทุกการโจมตีระหว่างพุ่ง |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/duelistinsultingcry.webp) | Intimidate | Tireless · Raging Cry | 2 | ระเบิดกำแพง + Empower คลื่นกระแทก + Rage |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | Tireless · Raging Cry | 2 | ระเบิดกำแพง + ดาเมจเคออส + Rage (ต้องมี Dagger) |

### ลำดับตัด Support Tier 2

| # | Support | ใส่ที่ | ทำแล้วได้อะไร |
|---|---|---|---|
| 1 | Raging Cry | Infernal Cry | ได้ Rage ทุกครั้งที่ใช้ Warcry |
| 2 | Urgent Totems I | Shockwave Totem | วางโทเท็มไว |
| 3 | Raging Cry | Whispers of the Damned | ได้ Rage |
| 4 | Raging Cry | Intimidate | ได้ Rage |
| 5 | Raging Cry | Fortifying Cry (Act 3) | เตรียมไว้ |
| เสริม | Hardy Totems I | Shockwave Totem | โทเท็มไม่แตกง่าย |

> ถ้าใส่ Talisman ไว้ชุดอาวุธ 2 ตัด **Ferocious Roar** ได้ พอได้ Fortifying Cry แล้วเอา Infernal Cry ไปใส่ใต้ Ferocious Roar — บิลด์เป้าหมาย TheWizardxSeadubs ใช้แบบนี้ **ได้อะไร:** Ferocious Roar ทริกเกอร์ Infernal Cry ให้เอง ไม่ต้องกดแยก

### พาสซีฟ (ล้าง 5 · เพิ่ม 21 · รวม 40)

| ลำดับ | รูป | Notable | ผล | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|---|
| ❌ | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/2handeddamage.webp) | ~~Singular Purpose~~ | ล้างทิ้ง | | ไม่ใช้อาวุธสองมือแล้ว เอาแต้มคืนไปลงที่อื่น |
| 6 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/stun2h.webp) | Crushing Verdict | ดาเมจโจมตี +50% · stun +30% · ตีช้าลง 5% | 1 | **ดาเมจก้อนใหญ่** แลกความเร็วนิดหน่อย |
| 7 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Admonisher | Warcry เร็วขึ้น 25% · cooldown เร็วขึ้น 25% | 2 | กด Warcry ระเบิดกำแพงได้**บ่อยขึ้นและไวขึ้น** |
| 8 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/attackspeed.webp) | Blood Rush | ความเร็วสกิล +6% · ค่ามานา 6% เปลี่ยนเป็นพลังชีวิต | 1 | ทุกอย่างเร็วขึ้น + มานาหมดช้าลง |
| 9 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Reverberating Impact | ทำลายเกราะ +25% · วงโจมตี +12% | หลัก | วงระเบิดกำแพงใหญ่ขึ้น + ทำลายเกราะมอนเร็วขึ้น |
| 10 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Vocal Empowerment | Warcry Empower การโจมตีเพิ่มอีก 1 ครั้ง | 2 | Warcry ครั้งเดียว**ได้ตีแรงเพิ่มอีกครั้ง** |

Node เล็ก: Empowered Attack 16% ×3 · ความเร็วสกิล 3% ×2 · ดาเมจโจมตี 12% ×3 · ดาเมจวงโจมตี 10% · Warcry cooldown 10% ×2 · +5 attribute ×5 (ไกด์ใส่ Jewel Socket ไว้อีก 1 ช่อง แต่ไม่ต่อกับ node อื่น กดในเกมไม่ได้ ข้ามได้)

---

## 4️⃣ Act 3

### ต้องทำ

- [ ] ⚠️ **Sandswept Marsh:** สุดโซนมีพื้นที่เล็กมีมอน rare 2 ตัวกับหีบ ฆ่าแล้วเปิดหีบ ได้ **Lesser Jeweller's Orb** แน่นอน → **เก็บไว้ใช้กับ Fortifying Cry**
- [ ] ตัด **Fortifying Cry** จาก Skill Gem เลเวล 9 อันแรก (ไกด์ใช้ 2 อันแรก)
- [ ] ⚠️ **ฆ่าบอส Azak Bog:** ได้ **Spirit +30** → ตัด **Attrition** หรือ **War Banner**
  - War Banner ดาเมจบอสดีกว่า แต่ต้องวางธงเอง
- [ ] เปลี่ยนโล่เป็น **Heraldric Tower Shield** (ตัวอย่างในไกด์: +57 Armour, Armour +27%) → **ดาเมจ Shield Wall เพิ่มตามเกราะโล่**
- [ ] Ascend ครั้งที่ 2 **ไม่บังคับ** — ช่วยรับดาเมจมาก แต่ข้ามได้ แล้วไปทำครั้งที่ 2 กับ 3 พร้อมกันตอนได้ Barya เลเวลสูงกว่า

### สกิล

| รูป | สกิล | Support | ทำแล้วได้อะไร |
|---|---|---|---|
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | **Fortifying Cry** 🆕 | Raging Cry · Fire Attunement · Close Combat I | ระเบิดกำแพง**ดาเมจเพิ่ม** + ได้ Guard ซับดาเมจ + Rage |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | Shield Wall | Rapid Attacks I · **Magnified Area II** · Fire Attunement | วงระเบิดใหญ่ขึ้นอีกขั้น |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | Magnified Area II | วงระเบิด Herald ใหญ่ขึ้น |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | Urgent Totems I · Hardy Totems I · Font of Mana | โทเท็มสร้าง**บ่อมานา ดูดมานาให้เรา** → ไม่ขาดมานาตอนสู้บอส |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/attritionskill.webp) | **Attrition** 🆕 | — | ยิ่งสู้บอสนานยิ่งแรง |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | Tireless · Raging Cry | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldcharge.webp) | Shield Charge | Rapid Attacks I | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteleapslam.webp) | Leap Slam | Rapid Attacks I | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | Tireless · Raging Cry | เหมือนเดิม |

### ลำดับตัด Support Tier 3

| # | เจม | สกิล support | Support | ท่า | ใส่ที่ | ทำแล้วได้อะไร |
| --- | --- | --- | --- | --- | --- | --- |
| ก่อน |  |  | Raging Cry → Fire Attunement | ![Fortifying Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry | ตัดก่อนถ้ายังไม่มีสำรอง · Rage + ดาเมจไฟ |
| 1 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/CloseCombatSupportGem.webp) | ![Close Combat I\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/closecombatsupport.webp) | Close Combat I | ![Fortifying Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry | **ยิ่งมอนอยู่ใกล้ยิ่งแรง** (บิลด์นี้ตีประชิดตลอด) |
| 2 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/IncreasedAreaOfEffectSupportGem.webp) | ![Magnified Area II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/increasedareaofeffectsupport.webp) | Magnified Area II | ![Shield Wall\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | Shield Wall | วงระเบิดใหญ่กว่า Magnified Area I |
| 3 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/IncreasedAreaOfEffectSupportGem.webp) | ![Magnified Area II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/increasedareaofeffectsupport.webp) | Magnified Area II | ![Herald of Ash\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | วง Herald ใหญ่ขึ้น |
| 4 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/CloseCombatSupportGem.webp) | ![Close Combat I\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/closecombatsupport.webp) | Close Combat I | ![Shield Wall\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | Shield Wall (หลังได้ Greater Jeweller's Orb) | ดาเมจกำแพงแรงขึ้นตอนยืนใกล้ |
| 5 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/ManaFountainSupportGem.webp) | ![Font of Mana\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/manafountainsupport.webp) | Font of Mana | ![Shockwave Totem\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | บ่อดูดมานา · ถ้ามีดูดมานาบนของแล้ว ใช้ **Prolonged Duration II** แทน (โทเท็มอยู่นานขึ้น) |

ถ้าได้ Lesser Jeweller's Orb เพิ่ม ใช้กับ Shockwave Totem ก่อน แล้วค่อย Infernal Cry → **ได้ช่อง support เพิ่ม**

### พาสซีฟ (+13 node รวม 53)

| ลำดับ | รูป | Notable | ผล | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|---|
| 11 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Cacophony | ดาเมจ Warcry +40% · วง Warcry +25% | 2 | Warcry ระเบิดกำแพงได้ไกลขึ้น + แรงขึ้น |
| 12 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Impact Force | ดาเมจวงโจมตี +25% · stun +20% · Slam มีโอกาสเกิด Aftershock 5% | 1 | กำแพงระเบิดแรงขึ้น + บางครั้ง Slam ทุบซ้ำเอง |
| 13 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Impact Area | วงโจมตี +12% (+12% ถ้าเพิ่งทำมอนมึน) | 1 | วงระเบิดใหญ่ขึ้น โดนมอนทั้งฝูง |

Node เล็ก: วงโจมตี 6% ×3 · ดาเมจ Warcry 16% ×2 · Power ของ Warcry 10% ×2 · +5 attribute ×3 (เริ่มเลือก STR)

**Ascendancy (ถ้าทำ Ascend 2):** ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus1.webp) Tantalum Alloy (ต้านทานไฟเต็ม) + ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus5.webp) Kitavan Engraving (เลือด +15%)

---

## 5️⃣ Act 4

### ต้องทำ

- [ ] ⚠️ **Ngakanu:** ได้ **Greater Jeweller's Orb** แน่นอนจากกลไกลีก → ใช้กับ **Shield Wall** (ได้ช่อง support ช่องที่ 4)
- [ ] ใส่ **Enraged Warcry I** ใน Fortifying Cry (ถอด Close Combat I ออก) — มี Rage พอจะใช้ได้โดยไม่ติด cooldown ตอนสู้บอส Rage จะเต็มตลอด
- [ ] เปลี่ยนโล่เป็น **Crucible Tower Shield** (ตัวอย่างในไกด์: +78 Armour, Armour +43%)

### สกิล

| สกิล | Support | ทำแล้วได้อะไร |
|---|---|---|
| Fortifying Cry | Fire Attunement · **Enraged Warcry I** · Close Combat I | **ใช้ Rage แทนรอ cooldown** → กดระเบิดกำแพงได้รัวๆ ตอนสู้บอส |
| Shield Wall | **Rapid Attacks II** · Magnified Area II · Fire Attunement · Close Combat I | วางเร็วขึ้นอีก + ช่องที่ 4 (จาก Greater Jeweller's Orb) ใส่ Close Combat ให้แรงขึ้น |
| Herald of Ash | Magnified Area II | เหมือนเดิม |
| Shockwave Totem | **Urgent Totems II · Hardy Totems II** · Font of Mana | วางเร็วขึ้นอีก + เลือดเยอะขึ้นอีก |
| Attrition | — | เหมือนเดิม |
| Infernal Cry | Tireless · Raging Cry · **Cooldown Recovery II** | **cooldown เร็วขึ้น** ใช้ได้บ่อยขึ้น |
| Shield Charge / Leap Slam | Rapid Attacks I | เหมือนเดิม |
| Whispers of the Damned | Tireless · Raging Cry | เหมือนเดิม |

### ลำดับตัด Support Tier 4

| # | เจม | สกิล support | Support | ท่า | ใส่ที่ | ทำแล้วได้อะไร |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/EnragedWarcrySupportGem.webp) | ![Enraged Warcry I\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/enragedwarcrysupport.webp) | Enraged Warcry I | ![Fortifying Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry (ถอด Close Combat I) | ใช้ Rage ข้าม cooldown → **Fortifying Cry ใช้ได้ไม่จำกัด**ถ้า Rage พอ |
| 2 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/FasterAttackSupportGem.webp) | ![Rapid Attacks II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/fasterattack.webp) | Rapid Attacks II | ![Shield Wall\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | Shield Wall | วางกำแพงเร็วกว่า Rapid Attacks I |
| 3 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/TotemPlacementSpeedSupportGem.webp) | ![Urgent Totems III\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/totemplacementspeedsupport.webp) | Urgent Totems III | ![Shockwave Totem\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | วางโทเท็มเร็วขึ้นอีก |
| 4 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/MoreTotemLifeSupportGem.webp) | ![Hardy Totems II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/moretotemlifesupport.webp) | Hardy Totems II | ![Shockwave Totem\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | โทเท็มเลือดเยอะขึ้นอีก |
| เสริม |  |  | Rapid Attacks II | ![Leap Slam\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteleapslam.webp) | Leap Slam | กระโดดเร็วขึ้น |
| เสริม | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/CooldownReductionSupportGem.webp) | ![Cooldown Recovery II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/cooldownreductionsupport.webp) | Cooldown Recovery II | ![Infernal Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry (ถ้าได้ Lesser Jeweller's Orb เพิ่ม) | cooldown เร็วขึ้น |

### พาสซีฟ (+18 node รวม 71)

| ลำดับ | รูป | Notable | ผล | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 14 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Behemoth | พลังชีวิต +3% · วงโจมตี +8% · Slam มีโอกาสเกิด Aftershock 10% | วงใหญ่ขึ้น + เลือดเพิ่ม + Slam ทุบซ้ำบ่อยขึ้น |
| 15 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/accuracystr.webp) | Nimble Strength | ดาเมจโจมตี +10% · ได้ความแม่นยำเท่าค่า STR | **ตีไม่ค่อยพลาด** (บิลด์นี้ STR เยอะ) |
| 16 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/shieldblock.webp) | Lay Siege | ดาเมจ +1% ต่อโอกาสบล็อก 1% | ถือ Tower Shield บล็อกสูง → **ดาเมจเพิ่มฟรี** |

Node เล็ก: +5 attribute ×8 (STR) · ดาเมจโจมตีตอนถือโล่ 10% ×3 · ดาเมจโจมตี 5% + แม่นยำ 6% ×2 · ดาเมจวงโจมตี ×2
ไกด์เอา Jewel Socket ที่กดไม่ได้ออกในช่วงนี้

---

## 6️⃣ Act 5–6

### ต้องทำ

- [ ] ⚠️ **Interlude 3:** ได้ Spirit เพิ่ม → ใส่ **Precision I** ใน Herald of Ash
- [ ] ถ้ามี gem แล้ว ใส่ **Sunder** ไว้ตีบอสหลังเกราะบอสแตก และ **Scavenged Plating** (ใช้ Spirit 30) — ตารางสกิลช่วงนี้ในไกด์ยังไม่มี 2 ตัวนี้ แต่ลำดับ support Tier 5 พูดถึงแล้ว ตารางแมพมีครบ

### สกิล

| รูป | สกิล | Support | ทำแล้วได้อะไร |
|---|---|---|---|
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry | **Heavy Swing · Enraged Warcry II · Close Combat II** | ดาเมจกายภาพเพิ่ม (ตีช้าลง) + ข้าม cooldown ด้วย Rage ดีขึ้น + ใกล้ยิ่งแรง |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | Shield Wall | Rapid Attacks II · Magnified Area II · Fire Attunement · Close Combat II | เร็ว · วงใหญ่ · ดาเมจไฟ · ใกล้ยิ่งแรง |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | Magnified Area II · **Precision I** | ระหว่างเปิด Herald **ได้ความแม่นยำเพิ่ม** → ตีโดนบ่อยขึ้น |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | Urgent Totems II · Hardy Totems II · Font of Mana | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/attritionskill.webp) | Attrition | **Cannibalism II** | ระหว่างเปิดบัฟ **ฆ่ามอนแล้วฟื้นพลังชีวิต** |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | Tireless · Raging Cry · Cooldown Recovery II | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteleapslam.webp) | Leap Slam | Frantic Rapid Attacks · Rage III | กระโดดเร็วมาก + ตีโดนได้ Rage |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldcharge.webp) | Shield Charge | Frantic Rapid Attacks · Rage III | พุ่งเร็วมาก + ได้ Rage → เติม Rage ไว้จ่าย Enraged Warcry |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | Tireless · Raging Cry · Cooldown Recovery II | เหมือนเดิม + cooldown เร็วขึ้น |

### ลำดับตัด Support Tier 5

| # | เจม | สกิล support | Support | ท่า | ใส่ที่ | ทำแล้วได้อะไร |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/EnragedWarcrySupportGem.webp) | ![Enraged Warcry II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/enragedwarcrysupport.webp) | Enraged Warcry II | ![Fortifying Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry (แทน Enraged Warcry I) | ข้าม cooldown ด้วย Rage ดีกว่าเวอร์ชัน I |
| 2 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/MeleePhysicalDamageSupportGem.webp) | ![Heavy Swing\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/meleephysicaldamagesupport.webp) | Heavy Swing | ![Fortifying Cry\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry (แทน Fire Attunement) | **ดาเมจกายภาพเพิ่ม** แลกความเร็วตี |
| 3 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/PrecisionSupportGem.webp) | ![Precision I\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/precisionsupport.webp) | Precision I | ![Herald of Ash\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash (หลังได้ Spirit จาก Interlude 3) | ความแม่นยำเพิ่ม ตีไม่พลาด |
| 4 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/FasterAttackSupportGem.webp) | ![Rapid Attacks III\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/fasterattack.webp) | Rapid Attacks III | ![Sunder\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutesunder.webp) | Sunder | ตีเร็วขึ้น |
| 5 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/MoreDurationSupportGem.webp) | ![Prolonged Duration II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/moredurationsupport.webp) | Prolonged Duration II | ![Scavenged Plating\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutescavengedplating.webp) | Scavenged Plating | **สแต็กเกราะอยู่นานขึ้น** |
| 6 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/RageSupportGem.webp) | ![Rage III\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/ragesupport.webp) | Rage III | ![Sunder\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutesunder.webp) | Sunder | ตีโดนได้ Rage + ตีเร็วขึ้นมากตอน Rage ยังไม่เต็ม |
| 7 |  |  | Rapid Attacks III + Rage III | ![Leap Slam\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteleapslam.webp) | Leap Slam | กระโดดเร็ว + ได้ Rage |
| 8 |  |  | Reinforced Totems II | ![Shockwave Totem\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem (แทน Font of Mana ถ้ามีดูดมานาแล้ว) | โทเท็ม**ต้านทานธาตุเพิ่ม** ไม่แตกง่ายกับบอสธาตุ |
| 9 | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/CannibalismSupportGem.webp) | ![Cannibalism II\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/support/4k/cannibalismsupport.webp) | Cannibalism II |  | spirit gem ตัวไหนก็ได้ | ฆ่ามอนฟื้นพลังชีวิต |

- สู้บอส: ใส่ **Close Combat II** ใน Shield Wall → ดาเมจบอสเพิ่ม
- ไม่ใช้ Leap Slam ก็ได้ เอาช่องไปใส่ Scavenged Plating แทน Cannibalism II

> [!warning] **Frantic Rapid Attacks** — มีคนในคอมเมนต์ไกด์บอกว่าหาไม่ได้แล้วใน 1.0 ถ้าหาไม่ได้ใช้ Rapid Attacks II/III แทน

### พาสซีฟ (+10 node รวม 80)

| ลำดับ | รูป | Notable | ผล | ทำแล้วได้อะไร |
|---|---|---|---|---|
| 17 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Bolstering Yell | ดาเมจ Empowered Attack +30% · วง Warcry +30% | การตีหลัง Warcry แรงขึ้นมาก + Warcry ระเบิดกำแพงไกลขึ้น |
| 18 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/Rage.webp) | Battle Trance | Rage สูงสุด +8 | **เก็บ Rage ได้มากขึ้น** → ดาเมจเพิ่ม + จ่าย Enraged Warcry ได้หลายครั้ง |

Node เล็ก: Rage สูงสุด +2 ×3 · Empowered Attack 16% · +5 attribute ×4 (STR)

---

## 7️⃣ Maps

### ต้องทำ

- [ ] ทำ **Ascend ครั้งที่ 3 ทันที** → ![\|28](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaFireResistAppliesToColdLightning.webp) **Coal Stoker** (+ node Fire Resistance)
- [ ] ใส่ค่าต้านทาน **ไฟ** อย่างเดียวให้มากที่สุด Coal Stoker จะให้ต้านทานน้ำแข็งกับสายฟ้าครึ่งหนึ่ง → ช่อง mod ที่เหลือใส่ **Rarity** ได้ก่อนคลาสอื่น
- [ ] หา **Thrillsteel** (หมวก unique) เร็วที่สุด → ตีเร็วขึ้นและวิ่งเร็วขึ้น
- [ ] หาคทาที่มี mod **ทำลายเกราะ (Armour Break)** จาก desecrated mod — Mark for Death ทำลายเกราะไม่ได้แล้วใน 1.0
- [ ] ซื้อ **Ahn's Citadel + Kaom's Madness** (lineage support คู่กัน เคลียร์แมพดีขึ้นมาก ปกติราคาไม่แพง)

### ไอเทมตัวอย่างในไกด์

| ช่อง | ของ | mod สำคัญ | ทำแล้วได้อะไร |
|---|---|---|---|
| อาวุธ | Warpick | +3 Lv Melee Skills · ดาเมจเพิ่มเป็นกายภาพ 21% · ทำลายเกราะ 2% ของดาเมจกายภาพ | Shield Wall เลเวลขึ้น 3 + **ทำลายเกราะบอส** ให้ Sunder ใช้ต่อ |
| โล่ | Vaal Tower Shield | +278 Armour · Armour +68% · ต้านทานไฟ +26% | **ดาเมจหลักของบิลด์** + ถึกขึ้น |
| เสื้อ | Warlord Cuirass (สีขาว) | — | เกราะฐานสูง (ต้องเป็นเสื้อขาว) |
| หมวก | **Thrillsteel** (unique) | | ตีเร็วขึ้น + วิ่งเร็วขึ้น |
| ถุงมือ | Massive Mitts | พลังชีวิต +160 · ตีเร็ว 5% · Rarity 15% | เลือด + วางกำแพงเร็ว + ของดรอปดีขึ้น |
| รองเท้า | Vaal Greaves | วิ่งเร็ว 30% · ต้านทานไฟ 31% · Rarity 15% | วิ่งเร็ว + ต้านทาน 3 ธาตุ (ผ่าน Coal Stoker) |
| สร้อย | Gold Amulet | +2 Lv Melee Skills · ต้านทานไฟ 31% · Rarity 15% | Shield Wall เลเวลขึ้น 2 + ต้านทาน |
| เข็มขัด | Rawhide Belt | พลังชีวิต +140 · ต้านทานไฟ 31% · ต้านทานเคออส 16% | เลือด + ต้านทาน |
| แหวน | Ruby Ring ×2 | ดูดเลือด 8% · ดูดมานา 7% · ต้านทานไฟ · Rarity | **ฟื้นเลือดและมานาจากการตี** |
| Charm | Ngamahu's Chosen (unique) | ใช้เองตอนโดนดาเมจไฟ | **ได้ Rage เต็มทันที** → จ่าย Enraged Warcry ต่อได้ (ข้อมูลจาก PoB) |

> [!tip] ออฟที่ต้องหาทุกช่องทุกช่วง อยู่อีกไฟล์
> 🛡️ [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-ออฟไอเทม|ออฟไอเทมแนะนำแต่ละช่วง]]

### สกิล

| รูป | สกิล | Support | ทำแล้วได้อะไร |
|---|---|---|---|
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/warriorshieldingcry.webp) | Fortifying Cry | Heavy Swing · Enraged Warcry II · **Heft · Brutality II** | Heft: **ดาเมจกายภาพสูงสุดต่อครั้งเพิ่ม** · Brutality: ดาเมจกายภาพเพิ่ม แลกธาตุลดครึ่ง |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldwall.webp) | Shield Wall | Rapid Attacks II · Magnified Area II · ![\|20](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageAhnChisel.webp) **Ahn's Citadel** · ![\|20](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DItems/Gems/New/NewSupport/Lineage/LineageKaom.webp) **Kaom's Madness** · Impale | Ahn's Citadel: กำแพงขึ้นตาม**รอยแยก (fissure)** แทนเส้นตรง · Kaom's Madness: **รอยแยกเพิ่มหลายเส้น** → กำแพงกระจายทั่วจอ **เคลียร์แมพทั้งจอ** · Impale: ตีติด Impale |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutescavengedplating.webp) | Scavenged Plating | Prolonged Duration II | ทำลายเกราะมอน → เกราะเรา + Thorns · สแต็กอยู่นานขึ้น |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/heraldofashskill.webp) | Herald of Ash | Magnified Area II · Precision I | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshockwavetotem.webp) | Shockwave Totem | Urgent Totems II · Hardy Totems II · Prolonged Duration II | โทเท็มอยู่นานขึ้น |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/brutesunder.webp) | Sunder | Prolonged Duration II · Frantic Rapid Attacks · Rage III | **ตีบอสหลังเกราะแตก** มอนรับดาเมจกายภาพเพิ่มนานขึ้น |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/shadowdarkwhispers.webp) | Whispers of the Damned | Tireless · Raging Cry · Cooldown Recovery II | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteinfernalcry.webp) | Infernal Cry | Tireless · Raging Cry · Cooldown Recovery II | เหมือนเดิม |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/bruteshieldcharge.webp) | Shield Charge | Frantic Rapid Attacks · Rage III · Efficiency II | พุ่งเร็ว + Rage + **ใช้มานาน้อยลง** ใช้รัวได้ |
| ![\|36](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/attritionskill.webp) | Attrition | — | เหมือนเดิม |

- ยังไม่มี Perfect Jeweller's Orb ให้ถอด Magnified Area II ออกจาก Shield Wall ก่อน
- ช่องสกิลไม่พอ: ใช้ **Unset Ring** หรือถอด Attrition / War Banner
- ธาตุกับเคออสที่โดนน้อยมาก ใช้ **Pure Brutality** แทน Brutality II ใน Fortifying Cry ได้
- มี Spirit เหลือจากของ: ใส่ ![\|24](https://cdn.poe2db.tw/image/art/2dart/skillicons/4k/beserkskill.webp) **Berserk** (ถอด Attrition / War Banner)

### พาสซีฟ (+46 node รวม 126)

| ลำดับ | รูป | Notable | ผล | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|---|
| 19 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ReducedSkillEffectDurationNode.webp) | Unyielding | ตีเร็วขึ้น 15% ถ้าเพิ่งโดนตี · โดนชะลอน้อยลง 8% | 1 | ยืนรับดาเมจอยู่แล้ว → **ตีเร็วขึ้นแทบตลอด** |
| 20 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Urgent Call | ใช้ Warcry ฟื้นพลังชีวิต/มานา 2% · Warcry เร็ว 24% · cooldown 18% | 2 | Warcry ไวขึ้น + **ฟื้นเลือดทุกครั้งที่ตะโกน** |
| 21 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/legstrength.webp) | Light on your Feet | วิ่งเร็ว 3% · ไม่ติด Hinder และ Maim | หลัก | **ไม่โดนทำให้ช้า** เดินในแมพคล่อง |
| 22 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Authority | cooldown เร็ว 10% · วงโจมตี +15% | 1 | วงใหญ่ขึ้น + สกิล cooldown กลับเร็ว |
| 23 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) | Tempered Defences | เกราะ +25% · เกราะ 15% กันธาตุ | หลัก | **ถึกขึ้น** ทั้งกายภาพและธาตุ |
| 24 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/dmgreduction.webp) | Polished Iron | เกราะ +25% · stun threshold เพิ่มตามเกราะบนของ | หลัก | ถึกขึ้น + **มึนยากขึ้น** |
| 25 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ArmourBreak2BuffIcon.webp) | Pile On | ผล Fully Broken Armour +30% | 1 | มอนที่เกราะแตกหมด **รับดาเมจเพิ่มอีก** |
| 26 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ElementalResistance2.webp) | Prism Guard | เกราะ 30% กันธาตุ | หลัก | **เกราะกันธาตุได้มากขึ้น** |
| 27 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/shieldblock.webp) | Greatest Defence | ดาเมจโจมตี +4% ต่อเกราะ/หลบหลีกบนโล่ทุก 75 | หลัก | โล่เกราะสูง → **ดาเมจเพิ่มอีกทาง** (โล่ 1,900 เกราะ ≈ +100%) |
| 28 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Roaring Cries | Warcry มี Power ขั้นต่ำ 10 | 2 | Warcry แรงเต็มที่แม้ไม่มีมอนรอบตัว (เช่นสู้บอสตัวเดียว) |
| 29 | ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/AreaDmgNode.webp) | Crushing Judgement | ทำลายเกราะนานขึ้น 25% · ดาเมจวงโจมตี +25% | หลัก | ดาเมจวงเพิ่ม + เกราะบอสแตกนานขึ้น |

Node เล็ก: เกราะ 15% ×3 · เกราะ 10% + กันธาตุ 5% ×3 · เกราะกันธาตุ 15% ×2 · วงโจมตี 6% ×2 · วิ่งเร็ว 1% ×2 · +5 attribute ×7 และอื่นๆ

---

## 8️⃣ Endgame (ตามไกด์)

### ต้องทำ

- [ ] **Ascend ครั้งที่ 4:** Dedication to Kitava · Heatproofing · Tribute to Utula · **ล้าง Tantalum Alloy**
- [ ] เข็มขัด: ไกด์ใช้ **Headhunter** (unique)
- [ ] โล่: Vaal Tower Shield ที่ Armour +140% · ลดดาเมจกายภาพเพิ่ม 8%
- [ ] คทา: ดาเมจกับมอนที่เกราะแตกหมด +41%

### พาสซีฟ (ล้าง 6 · เพิ่ม 17 · รวม 137)

| รูป | Notable | ผล | ชุดอาวุธ | ทำแล้วได้อะไร |
|---|---|---|---|---|
| ❌ | ~~Burning Strikes~~ · ~~Behemoth~~ | ล้างทิ้ง | | เอาแต้มไปลงสาย Fissure / Armour Break ที่คุ้มกว่า |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/WarCryEffect.webp) | Inherited Strength | Warcry มีโอกาส 15% Empower การโจมตีเพิ่ม 3 ครั้ง | 2 | บางครั้ง Warcry ครั้งเดียวได้ตีแรงเพิ่ม 3 ครั้ง |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/ArmourBreak2BuffIcon.webp) | The Molten One's Gift | ต้านทานไฟ +10% · Fully Broken Armour +15% และเพิ่มดาเมจไฟที่มอนโดน | หลัก | มอนเกราะแตก**รับดาเมจไฟเพิ่มด้วย** (บิลด์มีดาเมจไฟเยอะ) |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/Support/UpheavalSupport.webp) | Devastation | โอกาส 30% สร้าง Fissure เพิ่ม | 1 | ใช้คู่ Kaom's Madness → **รอยแยกเยอะขึ้น กำแพงเยอะขึ้น** |
| ![\|32](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/Support/UpheavalSupport.webp) | Ruination | โอกาส 30% ให้ Fissure แตกกิ่งเพิ่ม | 1 | รอยแยกแตกกิ่ง → กำแพงกระจายกว้างขึ้นอีก |

---

## 🎯 ช่วงสุดท้าย: เปลี่ยนเป็นบิลด์ TheWizardxSeadubs

> [!caution] ส่วนนี้ผมเทียบเอง ไม่ได้มาจากไกด์
> เทียบบิลด์ Endgame ของไกด์กับตัวละคร [[10-Games/Path-of-Exile-2/05-Builds/Smith-of-Kitava-Shield-Wall|TheWizardxSeadubs]] ทำตอนของพร้อมแล้ว ยังไม่ได้ทดสอบว่าต้องเปลี่ยนทีละขั้นยังไง

| หัวข้อ | ไกด์ Endgame | TheWizardxSeadubs | เปลี่ยนแล้วได้อะไร |
|---|---|---|---|
| Keystone | — | ![\|24](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/KeystoneBloodMagic.webp) **Blood Magic** (ไม่มีมานา สกิลกินเลือด) | ไม่ต้องหามานา/ดูดมานา · ช่อง mod มานาไปใส่อย่างอื่น · ต้องมีฟื้นเลือดสูง |
| Ascendancy | Coal Stoker · Fire Res · Tribute to Utula · Dedication · Heatproofing · Flowing Metal · Molten Symbol · Kitavan Engraving | ไม่มี Coal Stoker / Tribute → ใช้ ![\|20](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus10.webp) Internal Layer · ![\|20](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus7.webp) Leather Bindings · ![\|20](https://cdn.mobalytics.gg/assets/poe-2/images/game/Art/2DArt/SkillIcons/passives/SmithofKitava/SmithOfKitavaNormalArmourBonus4.webp) Support Straps แทน | **โดนคริไม่แรงขึ้น** · ฟื้นเลือด 3%/วิ · STR +20% |
| Shield Wall support | Rapid Attacks II · Magnified Area II · Ahn's Citadel · Kaom's Madness · Impale | Rapid Attacks II · Heft · Close Combat II · Heavy Swing · Atalui's Bloodletting | เน้น**ดาเมจต่อครั้ง**มากกว่าเคลียร์ทั้งจอ · Atalui's: จ่ายเลือดแทนมานา แล้วได้ดาเมจกายภาพเพิ่มตามเลือดที่จ่าย (เข้ากับ Blood Magic) |
| Warcry | Fortifying · Infernal · Whispers of the Damned | Fortifying · Ferocious Roar → Infernal Cry (Talisman ชุดอาวุธ 2) | Infernal Cry ถูกทริกเกอร์เอง ไม่ต้องกด |
| เข็มขัด | Headhunter | Mageblood | Flask ทำงานตลอด (ของแพงมาก) |
| ค่าต้านทาน | พึ่ง Coal Stoker | ใส่จากของครบแล้ว | แต้ม Ascendancy ไปลงด้านรับดาเมจแทน |

**ทำไมเป้าหมายไม่ใช้ Coal Stoker:** ของบน TheWizardxSeadubs ใส่ค่าต้านทานครบ 75% ทุกธาตุเองแล้ว แต้ม Ascendancy เลยเอาไปลงด้านรับดาเมจแทน — นี่คือที่ผมเข้าใจจากการเทียบ

---

## ⚔️ วิธีเล่นหลัง Lv 22

> [!important] คอมโบละเอียดทุกช่วงอยู่อีกไฟล์
> ⭐ [[10-Games/Path-of-Exile-2/05-Builds/SoK-Shield-Wall-คอมโบสกิล|คอมโบสกิลแต่ละช่วง]] — ปุ่มแนะนำ · ลำดับกดเคลียร์ฝูง · ลำดับกดสู้บอส ตั้งแต่ Act 1 ถึงบิลด์เป้าหมาย

**เคลียร์มอน:** วาง Shield Wall แล้วใช้ Warcry หรือ Shield Charge ให้กำแพงระเบิด ยิ่งถึงช่วงแมพ ยิ่งใช้ Shield Charge บ่อยยิ่งเคลียร์เร็ว

**สู้บอส:**
1. วาง Shockwave Totem
2. Infernal Cry + Fortifying Cry (เมื่อได้แล้ว)
3. กด Shield Wall รัวๆ
4. เกราะบอสแตกแล้วใช้ Sunder (เมื่อได้แล้ว)
5. วนซ้ำ

## 🎁 ของรางวัลเควสต์ที่ไกด์เลือก

| Act | เควสต์ | เลือก | ทำแล้วได้อะไร |
|---|---|---|---|
| 2 | Valley of the Titans — Medallion | ช่อง Charm +1 · Charm ชาร์จเร็ว 30% | ใส่ Charm ได้อีกอัน (Charm ใช้เองอัตโนมัติ เช่นแก้มึน/แก้ช็อก) |
| 3 | The Venom Crypts — Venom Draught | Stun Threshold +25% | **มึนยากขึ้น** ยืนตีได้ต่อเนื่อง |
| 4 | Whakapanu Island — Great White One | เกราะ 15% กันธาตุ | เกราะกันธาตุมากขึ้น เข้ากับ Flowing Metal |
| 4 | Halls of the Dead — Tribal Medicine | เกราะ 15% กันธาตุ | เหมือนข้างบน |
| 4 | Halls of the Dead — Tawhoa's / Tasalio's / Ngamahu's Test | ต้านทานสายฟ้า / น้ำแข็ง / ไฟ +5% | ต้านทานเต็มง่ายขึ้น |
| 4 | Abandoned Prison — Goddess of Justice | ฟื้นพลังชีวิตจาก Flask +30% | Flask เลือดฟื้นมากขึ้น |

## ⚠️ ของแน่นอนที่ห้ามพลาด (รวม)

- [ ] Act 1 — คุย **Leitis** หลังฆ่า Executioner → Skill Gem Lv 5 (Perfect Strike)
- [ ] ทุก Act — เก็บ **Normal Body Armour** ที่ใส่ได้เข้าคลัง
- [ ] Act 2 — **Valley of the Titans:** Lesser Essence of Enhancement + Gnawed Rib (Abyss)
- [ ] Act 2 — **Mawdun Mines** บอส → Skill Gem Lv 6 (Shockwave Totem)
- [ ] Act 2 — **Halani Gates** ฆ่า Jamanra ครั้งแรก → Skill Gem Lv 7 (Shield Wall)
- [ ] Act 2 — **Deshar** มอน rare 2 ตัว → Barya (Ascend ครั้งแรก)
- [ ] Act 2 — Lesser Jeweller's Orb จากกลไกลีก (ยังไม่ยืนยันที่)
- [ ] Act 3 — **Sandswept Marsh** หีบท้ายโซน → Lesser Jeweller's Orb (Fortifying Cry)
- [ ] Act 3 — **Azak Bog** บอส → Spirit +30
- [ ] Act 4 — **Ngakanu** → Greater Jeweller's Orb (Shield Wall)
- [ ] Interlude 3 — Spirit เพิ่ม (Precision I)

## ❓ ยังไม่แน่ใจ / ต้องเช็กในเกม

- [ ] เลเวลตัวละครตอนจบแต่ละ Act — ไกด์บอกแค่ Lv 14 (จบ Act 1) กับ Lv 22 (เปลี่ยนสกิล)
- [ ] Lesser Jeweller's Orb ของ Act 2 อยู่โซนไหนใน 1.0
- [ ] Frantic Rapid Attacks ยังหาได้ไหม
- [ ] Whispers of the Damned คุ้มไหม (ไกด์บอกต้องลองใน 1.0 ก่อน)
- [ ] ลำดับเปลี่ยนจากไกด์ Endgame ไปเป็นบิลด์ TheWizardxSeadubs
- [x] Ngamahu's Chosen (Charm) ทำอะไร — ใช้เองตอนโดนดาเมจไฟ ได้ Rage เต็ม (ข้อมูล unique ใน PoB)

---

← [[10-Games/Path-of-Exile-2/05-Builds/Smith-of-Kitava-Shield-Wall|บิลด์เป้าหมาย]] · [[10-Games/Path-of-Exile-2/00-Index|หน้าแรก PoE2]]
