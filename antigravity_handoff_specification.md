# โปรเจกต์: แผนที่ดาวดาราศาสตร์ & โหราศาสตร์อินเดีย (Sky Map + Jyotish Engine)

เอกสารนี้เป็นข้อกำหนดทางเทคนิค (Technical Specification) และแผนงานสำหรับส่งต่อให้ AI Agent (Antigravity) เพื่อพัฒนาเว็บแอปพลิเคชันแบบ **Single-File HTML** หรือ **Modular Web App** ที่ผสาน **แผนที่ท้องฟ้าจริง (Astronomy)** เข้ากับ **ผังดวงชะตาแบบอินเดีย (Vedic / Sidereal Astrology)** บนฐานข้อมูลและการคำนวณเดียวกัน

---

## 1. ภาพรวมสถาปัตยกรรม (Architecture Overview)

ระบบแบ่งออกเป็น **3 ชั้นหลัก (Layers)**:
1. **Calculation Engine (Core Math):** คำนวณพิกัดดาวจริงตามวัน-เวลา (UTC) และพิกัดผู้สังเกต (Lat/Lon) โดยใช้ระบบอ้างอิงทั้ง Equatorial (`RA`, `Dec`), Horizontal (`Alt`, `Az`) และ Ecliptic Longitude ($\lambda$)
2. **Astronomical Sky View (HTML5 Canvas):** แสดงทรงกลมท้องฟ้าจริงแบบ Azimuthal Equidistant Projection (มองเงยหน้า: Zenith อยู่ตรงกลาง, E ซ้าย, W ขวา) พร้อมเส้นสุริยวิถี (Ecliptic), เส้นศูนย์สูตรฟ้า, เส้นแบ่ง 12 ราศีนิรายนะ, ดาวฤกษ์หลัก (โยคดารา), เส้นเชื่อมกลุ่มดาวสากล และตำแหน่งดาวเคราะห์จริง
3. **Jyotish Chart & Table View (SVG / CSS Grid):** แสดงผังดวงแบบ **อินเดียใต้ (South Indian Chart)** และ/หรือ **อินเดียเหนือ (North Indian Chart)** พร้อมตารางสรุปรายละเอียด (องศาสายนะ, องศานิรายนะ, ราศี, นักษัตร 27 กลุ่ม, บาท/Pada, และลัคนา)

---

## 2. ข้อกำหนดทางเทคนิค (Technical Requirements)

### 2.1 ไลบรารีที่แนะนำ
* **`astronomy-engine`** (CDN หรือ ES Module): ใช้คำนวณตำแหน่งดวงอาทิตย์ ดวงจันทร์ ดาวเคราะห์ 5 ดวง (อังคาร, พุธ, พฤหัส, ศุกร์, เสาร์) และเวลาดาราคติ (GST/LST) ได้ในเบราว์เซอร์โดยไม่ต้องใช้ Backend
* **HTML5 Canvas API:** สำหรับเรนเดอร์แผนที่ท้องฟ้าจริงที่รองรับการอัปเดตแบบเรียลไทม์ (Play/Pause/Scrubbing)
* **SVG / CSS Grid:** สำหรับเรนเดอร์ตารางดวงชะตาอินเดียใต้ (4x4 Grid)

### 2.2 สูตรและมาตรฐานการคำนวณโหราศาสตร์อินเดีย (Jyotish)
* **อายนางศะ (Ayanamsa):** ใช้ระบบ **ลาหิรี (Lahiri / Chitrapaksha)**
  * ค่าอ้างอิงฐานปี ค.ศ. 2000 (J2000.0): ประมาณ $23.857°$ และเพิ่มขึ้นจาก Precession ปีละประมาณ $50.29''$ ($\approx 0.0139694°/\text{ปี}$)
  * ตัวอย่างปี ค.ศ. 2026: $\text{Ayanamsa} \approx 24.22°$
* **การแปลงสายนะ $\to$ นิรายนะ:**
  $$\lambda_{\text{sidereal}} = (\lambda_{\text{tropical}} - \text{Ayanamsa} + 360) \bmod 360$$
* **ราศี (Rashi):**
  * แบ่ง 12 ราศี ราศีละ $30°$ (`rashiIndex = Math.floor(sidereal / 30)`)
* **นักษัตร (Nakshatra) & บาท (Pada):**
  * แบ่ง 27 นักษัตร นักษัตรละ $13° 20'$ ($\frac{360}{27}$)
  * แต่ละนักษัตรแบ่งเป็น 4 บาท บาทละ $3° 20'$
* **ราหู-เกตุ (Rahu / Ketu - Lunar Nodes):**
  * คำนวณ **Mean Lunar Ascending Node** จาก Julian Centuries ($T = \frac{\text{JD} - 2451545.0}{36525}$):
    $$\Omega_{\text{tropical}} = (125.04452 - 1934.136261 \cdot T) \bmod 360$$
  * **เกตุ (Ketu):** $(\Omega + 180) \bmod 360$
  * นำไปลบ Ayanamsa เพื่อแปลงเป็นพิกัดนิรายนะ
* **ลัคนา (Ascendant / Lagna):**
  * จุดตัดระหว่างเส้นสุริยวิถี (Ecliptic) กับเส้นขอบฟ้าทิศตะวันออก (Eastern Horizon) ณ เวลา $\text{LST}$ และละติจูด $\text{Lat}$:
    $$\lambda_{\text{asc}} = \text{atan2}\left(\cos(\text{LST}),\; -\sin(\text{LST})\cos(\varepsilon) - \tan(\text{Lat})\sin(\varepsilon)\right)$$
  * แปลงเรเดียนเป็นองศา $[0, 360)$ แล้วลบด้วย Ayanamsa

---

## 3. สิ่งที่ทำเสร็จแล้ว (Current Baseline)

1. **ระบบแปลงพิกัดท้องฟ้า (Pure JS):**
   * `toJulianDate(date)`, `getLST(date, lonDeg)`
   * `equatToHoriz(raDeg, decDeg, latDeg, lstDeg)` $\to$ `{ alt, az }`
   * `eclipticToEquat(lonDeg)` $\to$ `{ ra, dec }`
   * `project(altDeg, azDeg)` แบบ Azimuthal Equidistant (E ซ้าย, W ขวา)
2. **การวาดท้องฟ้าบน Canvas:**
   * วงกลมมุมเงย ($0°$, $30°$, $60°$), เส้นศูนย์สูตรฟ้า, เส้นสุริยวิถี
   * ป้ายชื่อ 12 ราศีนิรายนะที่วางตรงกับตำแหน่งจริงบนเส้นสุริยวิถี
   * ฐานข้อมูล **โยคดารา (Yogataras)** เบื้องต้น 17 ดวง (เช่น อัศวินี, กฤตติกา, โรหิณี, อารทรา, จิตรา/Spica, เชษฐา/Antares)
   * ตัวควบคุมเวลา (UTC DateTime, Lat/Lon, ปุ่ม Now, ปุ่ม Play/Pause เร่งเวลา)
3. **ต้นแบบผังดวงอินเดียใต้ (South Indian Chart):**
   * Grid 4x4 ที่ยึดตำแหน่งราศีคงที่ (มีนอยู่มุมซ้ายบน, เมษช่องถัดมา)
   * ฟังก์ชัน `calcVedicData(tropicalDeg)` คืนค่า `sidereal`, `rashiIndex`, `degInRashi`, `nakName`, `pada`

---

## 4. แผนงานที่ต้องให้ Antigravity พัฒนาต่อ (Next Steps / Tasks)

### Phase 1: เชื่อมต่อ `astronomy-engine` และรวมหน้าจอ (Dual View)
- [ ] โหลด `astronomy-engine` (เช่น ผ่าน CDN jsdelivr) ในไฟล์ HTML
- [ ] เขียนฟังก์ชันคำนวณพิกัดจริงของดาวเคราะห์ 7 ดวง (อาทิตย์, จันทร์, อังคาร, พุธ, พฤหัสบดี, ศุกร์, เสาร์) ทั้งแบบ `RA/Dec` (สำหรับ Canvas) และ `Ecliptic Longitude` (สำหรับโหราศาสตร์อินเดีย)
- [ ] คำนวณราหู-เกตุ (Mean Node) และลัคนา (Ascendant) แบบเรียลไทม์
- [ ] รวม **Canvas ท้องฟ้าจริง** และ **South Indian Chart + ตารางนักษัตร** ให้อยู่ในหน้าเดียวกัน (Responsive Dual View) และอัปเดตพร้อมกันเมื่อเปลี่ยนเวลา/พิกัด

### Phase 2: ยกระดับการแสดงผลแผนที่ท้องฟ้า (Canvas Enhancement)
- [ ] เพิ่มดาวฤกษ์หลักของ **27 นักษัตรให้ครบทั้ง 27 ดวง** พร้อมข้อมูลขนาดความสว่าง (Magnitude) และชื่อสากล (IAU)
- [ ] เพิ่มข้อมูล **เส้นเชื่อมกลุ่มดาวสากล (Constellation Stick Figures)** อย่างน้อย 12 กลุ่มดาวจักรราศี + กลุ่มดาวเด่น (เช่น Orion, Ursa Major, Cassiopeia, Scorpius)
- [ ] พล็อตจุด **ดาวเคราะห์ทั้ง 7 + ราหู-เกตุ + จุดลัคนา (Ascendant)** ลงบนเส้นสุริยวิถีใน Canvas ด้วยสีและสัญลักษณ์ที่ชัดเจน
- [ ] เพิ่มระบบ **Hover / Tooltip** บน Canvas เมื่อนำเมาส์ชี้ดาวหรือดาวเคราะห์ให้แสดงรายละเอียด (ชื่อไทย/สากล, ราศี, องศา, นักษัตร, Alt/Az)

### Phase 3: ฟีเจอร์ขั้นสูง (Advanced Features)
- [ ] เพิ่มตัวเลือก **Time Zone** (ค่าเริ่มต้น `UTC+7` กรุงเทพฯ) เพื่อให้ผู้ใช้กรอกเวลาท้องถิ่นได้สะดวกโดยไม่ต้องแปลงเป็น UTC เอง
- [ ] เพิ่มตัวเลือกสลับผังดวงระหว่าง **อินเดียใต้ (South Indian)** และ **อินเดียเหนือ (North Indian Diamond Chart)**
- [ ] เพิ่มสูตรคำนวณ **อายนางศะแบบละเอียดตามปี/วันจริง** (แทนค่าคงที่ `24.22`) และอาจเพิ่มตัวเลือกสลับระหว่าง Lahiri, Raman, และ KP
- [ ] เพิ่มปุ่ม **ค้นหาตำแหน่งอัตโนมัติ (Geolocation API)** และรายชื่อเมืองสำคัญในประเทศไทย
- [ ] (Optional) เพิ่มระบบ **โหมดกลางคืน (Red Night-Vision Mode)** สำหรับการนำไปดูดาวภาคสนามจริง

---

## 5. แนวทาง UI/UX และข้อควรระวัง (Guidelines)
* **Theme:** Dark Mode โทนดาราศาสตร์ (Background `#090c12`, Panel `#161b22`, Border `#30363d`, Accent `#58a6ff` และ `#f2cc60`)
* **Single Source of Truth:** ฟังก์ชันเรนเดอร์ Canvas และตารางโหราศาสตร์ต้องรับออบเจกต์ข้อมูล `ephemerisData` ชุดเดียวกันเสมอ เพื่อป้องกันความคลาดเคลื่อนของตำแหน่งดาวระหว่างสองหน้าต่าง
* **Responsive Design:** บนหน้าจอคอมพิวเตอร์ให้วาง Canvas และผังดวงแบบเคียงข้างกัน (Side-by-side) ส่วนบนมือถือให้เรียงต่อกันแนวตั้ง
* **Performance:** เมื่อกด Play เวลา ให้ใช้ `requestAnimationFrame` หรือ `setInterval` ที่คุมความลื่นไหล และหลีกเลี่ยงการสร้าง DOM Element ใหม่ทั้งหมดในทุกเฟรมหากไม่จำเป็น (อัปเดตเฉพาะค่าข้อความหรือใช้ Canvas วาดซ้ำ)