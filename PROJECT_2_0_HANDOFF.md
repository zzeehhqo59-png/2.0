# Project 2.0 — Guardian Tales fan animation

## เป้าหมายและข้อกำหนด
- โปรเจกต์อิสระจาก EVA Video Engine ห้ามแก้ repo เดิม
- รักษาภาพ pixel art และการเคลื่อนไหวต้นฉบับ ไม่สร้างท่าทางใหม่โดยไม่จำเป็น
- ใช้ไฟล์ที่ชุมชนหรือผู้พัฒนาเผยแพร่ไว้แล้ว ไม่เริ่มจากการแกะ APK
- อย่าอ้างว่าทุกตัวละครใช้ skeleton ร่วมกันได้จนกว่าจะทดสอบจริง
- ห้าม commit ไฟล์เกมที่สิทธิ์การเผยแพร่ยังไม่ชัดเจน เนื่องจาก repo นี้เป็น public
- ตรวจสถานะ GitHub และอ่านเอกสารนี้ก่อนเริ่มงานครั้งต่อไป

## v0.1: Animation Lab
เปิด index.html ด้วยเบราว์เซอร์ (ต้องมีอินเทอร์เน็ตสำหรับ Spine Web Player 3.8)
1. กดตัวอย่าง Spine ทางการเพื่อทดสอบ runtime (ไม่ใช่ Guardian Tales)
2. เลือก skeleton .json/.skel/.bytes, .atlas และไฟล์ภาพที่ atlas ระบุ
3. เลือกท่าทางและ skin จากตัวเลือกของ player
4. บันทึก inventory ของท่าทางเป็น JSON
5. เทียบ skeleton JSON สองตัวเพื่อคัดกรองการใช้ท่าทางร่วมกัน

ไฟล์ที่เลือกถูกอ่านบนอุปกรณ์โดยหน้าเว็บ ไม่ส่งไปยัง GitHub. Runtime เป็น dependency ภายนอก จึงต้องตรวจ license และความน่าเชื่อถือก่อนใช้ผลิตจริง.

## แหล่งเริ่มต้น
- https://www.spriters-resource.com/mobile/guardiantales/ — คลัง sprites; ไม่ได้ยืนยันว่าแต่ละชุดมี motion data
- https://github.com/gt-wikia/spine2json — เครื่องมือชุมชนแก้ scale attachment ที่หายไป
- https://esotericsoftware.com/files/spine-player/3.8/spine-player.js — runtime ที่เลือกเพื่อทดสอบเบื้องต้น
- https://esotericsoftware.com/spine-runtimes-license — เงื่อนไข runtime

## Acceptance gates (ลำดับงาน)
- [ ] เล่นตัวอย่าง Spine ผ่านเบราว์เซอร์จริง
- [ ] หาไฟล์ Guardian Tales ที่เข้าถึงได้จริงและตรวจสิทธิ์การใช้
- [ ] เล่นอนิเมชั่นจริงอย่างน้อยหนึ่งตัวละคร ตรวจสัดส่วน/alpha/ความคมของพิกเซล
- [ ] เทียบอย่างน้อยสอง skeleton และทดสอบการนำ motion ข้ามตัวละครจริง
- [ ] จัด inventory ตามตัวละคร ทิศทาง ชื่อท่าทาง ระยะเวลา
- [ ] Scene director, timeline, camera, audio sync และ render video
- [ ] ตรวจผลวิดีโอจริง

สถานะเริ่มต้น: มีโค้ดหน้าเว็บสำหรับ local import และ structural comparison; ยังไม่มีชุด asset ของเกมที่ทดสอบผ่าน และยังไม่ใช่ระบบผลิต MP4. Runtime 3.8 เป็นสมมติฐานจากเครื่องมือชุมชน ต้องตรวจเวอร์ชันของแต่ละ asset.
