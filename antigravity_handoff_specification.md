# โปรเจกต์: แผนที่ดาวดาราศาสตร์ & ชโยติษ (Sky Map + Jyotish Engine)

เอกสารนี้เป็นข้อกำหนดทางเทคนิค (Technical Specification) และบันทึกสถานะการพัฒนาเว็บแอปพลิเคชันแบบ **Single-File HTML** (`veda/index.html`) ที่ผสาน **แผนที่ท้องฟ้าจริง 2 ด้าน (Astronomy)**, **หน้าปัดจักรราศีชโยติษ (ราศี · นวางค์ · นักษัตร)**, **ผังดวงชโยติษ (South / North Indian)**, **ภาพและความสว่างดวงจันทร์ 3 มิติ** และ **แผนที่ระบบสุริยะพระอาทิตย์เป็นศูนย์กลาง** บนฐานข้อมูลและการคำนวณเดียวกัน (Single Source of Truth)

---

## 1. ภาพรวมสถาปัตยกรรม (Architecture Overview)

ระบบใน `veda/index.html` แบ่งออกเป็น **6 ส่วนหลัก (Layers)**:
1. **Calculation Engine (Core Math & Single Source of Truth):** `buildEphemerisData()` ใช้ `astronomy-engine@2.1.19` (jsDelivr CDN) พร้อม **Pure JS Keplerian + Meeus Fallback** เมื่อใช้งานออฟไลน์ คำนวณพิกัด Equatorial (`RA`, `Dec`), Horizontal (`Alt`, `Az`), Tropical/Sidereal Ecliptic Longitude ($\lambda$), สถานะพักร์ (`℞`), 27 นักษัตร, 108 นวางค์ (D-9), จุดมุม 4 ทิศ (4 Kendra Angles), ข้อมูลดิถี/ความสว่างดวงจันทร์ และพิกัดระบบสุริยะ (Heliocentric)
2. **Two-Sided Astronomical Sky View (`renderSkyDome`):** แผนที่ท้องฟ้าจริงแบบ Azimuthal Equidistant Projection แสดงได้ทั้ง **2 ด้านคู่กัน** (`ซีกบน Zenith Up` และ `ซีกล่าง Nadir Down` — E ซ้าย, W ขวา) รองรับ **Zoom & Pan (`1.0×`–`5.0×`)** และขยายเต็มความกว้างหน้าจอ พร้อม **เส้นสุริยมรรค (Ecliptic)** (ขีดตั้งฉากแบ่ง 12 ราศี), **เส้นจันทรมรรค (Lunar Orbit $\pm 5.145^\circ$)** (ขีดตั้งฉากแบ่ง 27 นักษัตร), ทางเดินรายวัน ☉/☽ (Diurnal), เส้นศูนย์สูตรฟ้า, 18 กลุ่มดาวสากล, 27 โยคดารา, ดาวฤกษ์สว่าง, ดาวเคราะห์ 7 ดวง, ราหู-เกตุ และจุดมุม 4 ทิศ
3. **Thai Astrological Chakra Dial (`renderChakraDial`):** หน้าปัด SVG ทวนเข็มนาฬิกา (ราศีเมษที่ 12 นาฬิกา) แสดงเฉพาะ 3 ชั้นหลัก (**12 ราศี + สเกล 1°/5°/10°**, **108 นวางค์** พร้อมเน้น **วรโคตม/Vargottama**, **27 นักษัตร**) + หมุดองศาดาวรอบวงนอกแบบกันซ้อนทับ (`resolveCalloutAngles`) + วงจักรกลาง 12 ราศี รองรับ **Zoom & Pan**, ขยายเต็มความกว้าง และสลับธีมมืด/สว่าง
4. **Jyotish Kundali & Ephemeris Table:** ผังดวงชะตานิรายนะสลับระหว่าง **อินเดียใต้ (South Indian 4x4 Grid)** และ **อินเดียเหนือ (North Indian Diamond SVG)**, กล่องสรุปจุดมุม 4 ทิศ + รายการโยคดารา 27 นักษัตร, การ์ดสรุปนวางค์ D-9 และตารางพิกัดรวม
5. **Moon Phase & 3D Illumination (`renderMoonCanvas` / `renderMoonSection`):** แรเงาพื้นผิวดวงจันทร์ 3 มิติ (Lommel-Seeliger + Lambert + Earthshine) พร้อมปรับมุมเอียงตามท้องฟ้าจริง (`skyTiltRad`), เปอร์เซ็นต์ความสว่าง, โชติมาตร (Mag), ดิถีไทย (ข้างขึ้น/ข้างแรม ค่ำ), อายุจันทร์, ระยะห่างโลก และวัฏจักร 8 ระยะ
6. **Heliocentric Solar System Map (`renderHelioCanvas` / `renderHelioSection`):** แผนที่ระบบสุริยะมีพระอาทิตย์ (☉) เป็นศูนย์กลาง วงโคจรดาวเคราะห์ (ปรับสเกล $r^{0.42}$) วงโคจรจันทร์รอบโลก (☽) พร้อม **เส้นมุมสัมพันธ์จากโลกไปยังดาวเคราะห์ทั้ง 5 ดวง, ดวงอาทิตย์ และดวงจันทร์**, ตาราง Elongation & Aspect (`กุม 0°`, `โยค 60°`, `ฉาก 90°`, `ตรีโกณ 120°`, `เล็ง 180°`) และรองรับ **Zoom & Pan**

---

## 2. ข้อกำหนดและสูตรการคำนวณ (Technical Formulas)

### 2.1 ไลบรารีและโหมดออฟไลน์
* **`astronomy-engine@2.1.19`** (jsDelivr CDN: `astronomy.browser.min.js`): คำนวณ `SiderealTime`, `Observer`, `Equator`, `Horizon`, `GeoVector`, `HelioVector`, `Ecliptic`, `Illumination`
* **Pure JS Fallback:** คำนวณด้วยองค์ประกอบวงโคจร Keplerian + สูตรดวงจันทร์ Meeus เพื่อให้เปิดใช้งานไฟล์เดี่ยวแบบออฟไลน์ได้ทันที (แสดงสถานะที่ `#engineBadge`)

### 2.2 สูตรมาตรฐานชโยติษ (Jyotish)
* **อายนางศะ (Ayanamsa):** คำนวณตาม Julian Centuries ($T = \frac{\text{JD} - 2451545.0}{36525}$) พร้อม Precession และ Nutation รองรับ 3 ระบบ:
  * **Lahiri (Chitrapaksha):** ฐาน J2000.0 $= 23.857092^\circ$ ($\approx 24.24^\circ$ ในปลายปี ค.ศ. 2026)
  * **B.V. Raman:** ฐาน J2000.0 $= 22.41033^\circ$
  * **Krishnamurti (KP):** ฐาน J2000.0 $= 23.75711^\circ$
* **การแปลงสายนะ $\to$ นิรายนะ:**
  $$\lambda_{\text{sidereal}} = (\lambda_{\text{tropical}} - \text{Ayanamsa} + 360) \bmod 360$$
* **ราศี (Rashi):** 12 ราศี ราศีละ $30°$ (`Math.floor(sidereal / 30)`)
* **นักษัตร (Nakshatra) & บาท (Pada):** 27 นักษัตร นักษัตรละ $13° 20'$ ($\frac{360}{27}$) แบ่ง 4 บาท บาทละ $3° 20'$
* **นวางค์ (Navamsa D-9):** 108 นวางค์ นวางค์ละ $3° 20'$ ($\frac{360}{108}$, 9 นวางค์/ราศี = 4 นวางค์/นักษัตร) โดยตำแหน่งที่ราศีนวางค์ตรงกับราศีเดิมถือเป็น **วรโคตม (Vargottama)**
* **ราหู-เกตุ (Rahu / Ketu - Mean Lunar Nodes):**
  $$\Omega_{\text{tropical}} = (125.04452 - 1934.136261 \cdot T + 0.0020708 \cdot T^2) \bmod 360, \quad \text{Ketu} = (\Omega + 180) \bmod 360$$
* **จันทรมรรค (Lunar Orbit Plane):** ระนาบเอียง $5.145^\circ$ เทียบกับสุริยมรรค ตัดกันที่ราหู ($\Omega$) และเกตุ ($\Omega + 180^\circ$):
  $$\beta_{\text{moon}}(\lambda) = \arctan\left(\tan(5.145^\circ)\sin(\lambda - \Omega_{\text{tropical}})\right)$$
* **จุดมุม 4 ทิศ (4 Kendra Angles):**
  * **ลัคนา (Ascendant / ภพ 1):**
    $$\lambda_{\text{asc}} = \text{atan2}\left(\cos(\text{LST}),\; -\sin(\text{LST})\cos(\varepsilon) - \tan(\text{Lat})\sin(\varepsilon)\right)$$
  * **อัสตลัคน์ (Descendant / ภพ 7):** $(\lambda_{\text{asc}} + 180) \bmod 360$
  * **มัธยลัคน์ (Midheaven / MC / ภพ 10):**
    $$\lambda_{\text{MC}} = \text{atan2}\left(\sin(\text{LST}),\; \cos(\text{LST})\cos(\varepsilon)\right)$$
  * **ปาตาลลัคน์ (Imum Coeli / IC / ภพ 4):** $(\lambda_{\text{MC}} + 180) \bmod 360$

---

## 3. สถานะการพัฒนา (Implementation Checklist)

### Phase 1: เชื่อมต่อ `astronomy-engine` และรวมหน้าจอ (Dual View)
- [x] โหลด `astronomy-engine@2.1.19` ผ่าน jsDelivr CDN พร้อม Pure JS Fallback ในไฟล์ `veda/index.html`
- [x] คำนวณพิกัดจริงของดาวเคราะห์ 7 ดวง (อาทิตย์, จันทร์, อังคาร, พุธ, พฤหัสบดี, ศุกร์, เสาร์) ทั้งแบบ `RA/Dec`, `Alt/Az` และ `Ecliptic Longitude` พร้อมตรวจจับสถานะพักร์ (`℞`)
- [x] คำนวณราหู-เกตุ และจุดมุม 4 ทิศ (**ลัคนา, อัสตลัคน์, มัธยลัคน์, ปาตาลลัคน์**) แบบเรียลไทม์
- [x] รวมหน้าจอ **แผนที่ท้องฟ้าจริง** + **หน้าปัดจักรราศี** + **South/North Indian Chart** + **ตารางพิกัด** โดยใช้ `ephem` จาก `buildEphemerisData()` ชุดเดียวกัน

### Phase 2: ยกระดับการแสดงผลแผนที่ท้องฟ้า (Canvas Enhancement)
- [x] เพิ่มดาวฤกษ์หลักของ **โยคดาราครบทั้ง 27 นักษัตร** พร้อมค่า Magnitude และชื่อ IAU + ดาวฤกษ์สว่างอ้างอิง
- [x] เพิ่ม **เส้นเชื่อมกลุ่มดาวสากล** ครบ 12 กลุ่มดาวจักรราศี + กลุ่มดาวเด่น (Orion, Ursa Major, Cassiopeia, Canis Major, Cygnus, Crux)
- [x] พล็อตจุดดาวเคราะห์ 7 ดวง + ราหู-เกตุ + จุดมุม 4 ทิศ พร้อม **เส้นสุริยมรรค** (ขีดแบ่ง 12 ราศี), **เส้นจันทรมรรค** (ขีดแบ่ง 27 นักษัตร) และทางเดินรายวัน ☉/☽
- [x] เพิ่มระบบ **Hover Tooltip** แสดงรายละเอียดเมื่อชี้เมาส์บนดาว ดาวเคราะห์ และจุดมุม

### Phase 3: ฟีเจอร์ขั้นสูง (Advanced Features)
- [x] ตัวเลือก **Time Zone** (ค่าเริ่มต้น `UTC+7` กรุงเทพฯ), ปุ่มปรับก้าวเวลา (`-1 วัน`, `-1 ชม.`, `+1 ชม.`, `+1 วัน`), ปุ่ม `เวลาปัจจุบัน` และ `▶ เล่นเวลา` (`requestAnimationFrame`)
- [x] สลับผังดวงระหว่าง **อินเดียใต้ (South Indian)** และ **อินเดียเหนือ (North Indian Diamond SVG)**
- [x] สูตรคำนวณ **อายนางศะตามวัน-เวลาจริง** พร้อมตัวเลือก **Lahiri**, **B.V. Raman**, และ **KP**
- [x] ปุ่ม **📍 ตำแหน่งฉัน (Geolocation API)**, รายชื่อเมืองสำคัญในไทย/โลก และจุดอ้างอิงพิเศษ **`★ บ้านเกิด จ.เลย` (`17.598148°N, 101.721396°E`)**
- [x] ระบบ **🔴 โหมดกลางคืน (Red Night-Vision Mode)** ครอบคลุมทั้ง DOM, Canvas และ SVG

### Phase 4: ส่วนเสริมที่พัฒนาเพิ่มเติม
- [x] **แผนที่ท้องฟ้า 2 ด้าน (`ซีกบน Zenith` / `ซีกล่าง Nadir` / `2 ด้านคู่กัน`)** พร้อมปุ่มขยายเต็มความกว้างหน้าจอ (`⛶ ขยายเต็มจอ`)
- [x] **หน้าปัดจักรราศี SVG 3 ชั้น** (12 ราศี · 108 นวางค์ · 27 นักษัตร) พร้อมหมุดองศาดาวกันซ้อนทับ, สลับธีมสว่าง/มืด และขยายเต็มความกว้างหน้าจอ
- [x] **ระบบซูมและเลื่อนดู (`createPanZoom` — `1.0×` ถึง `5.0×`)** ทั้งบนแผนที่ท้องฟ้า 2 ด้าน, หน้าปัดจักรราศี และแผนที่ระบบสุริยะ
- [x] **ส่วนแสดงความสว่างและภาพดวงจันทร์ 3 มิติ** (`#moonCanvas`, % Illumination, Mag, ดิถีไทย, อายุจันทร์, ระยะห่างโลก, วัฏจักร 8 ระยะ)
- [x] **แผนที่ระบบสุริยะพระอาทิตย์เป็นศูนย์กลาง** (`#helioCanvas`) พร้อมเส้นมุมสัมพันธ์จากโลกไปยังดาวเคราะห์ทั้ง 5 ดวง, ดวงอาทิตย์, ดวงจันทร์ และตาราง Elongation/Aspect

---

## 4. แนวทาง UI/UX และโครงสร้างไฟล์
* **ไฟล์หลัก:** `veda/index.html` (Single-File HTML ใช้งานได้ทันทีโดยไม่ต้อง Build; คงไฟล์ต้นแบบเดิม `veda/gemini-code-1797561768249.html` ไว้สำหรับอ้างอิง)
* **Theme:** Dark Mode โทนดาราศาสตร์ (`#090c12`, `#161b22`, `#30363d`, `#58a6ff`, `#f2cc60`) รองรับ Red Night-Vision Mode และ Light Dial Mode สำหรับหน้าปัดจักรราศี
* **Single Source of Truth:** ทุกมุมมอง (แผนที่ท้องฟ้า 2 ด้าน, หน้าปัดจักรราศี, ผังดวง South/North, ตารางพิกัด, ดวงจันทร์ 3 มิติ และแผนที่ระบบสุริยะ) รับข้อมูลชุดเดียวกันจาก `buildEphemerisData()` เสมอ
