# Transposition

## นิยามตาม CISSP Glossary

* A classical cipher that rearranges the positions of plaintext characters according to a key without changing the actual characters themselves.

## นิยามตาม Imperva

* A transposition cipher is a method of encryption in which the positions held by plaintext characters are shifted according to a regular system so that the ciphertext constitutes a permutation of the plaintext.

## คำแปล ด้วย GenAI

* ChatGPT -> เป็นเทคนิคการเข้ารหัสลับแบบดั้งเดิม (Classical Cipher) ที่ทำงานโดยการสลับตำแหน่งหรือจัดเรียงลำดับของตัวอักษรในข้อความเดิม (Plaintext) ตามรูปแบบหรือกุญแจ (Key) ที่กำหนด เพื่อสร้างข้อความเข้ารหัส (Ciphertext) โดยไม่ได้เปลี่ยนตัวอักษรเป็นตัวอื่น ทำให้ข้อมูลอ่านไม่รู้เรื่องแต่ตัวอักษรทั้งหมดยังคงอยู่ครบ
* Gemini -> คือรูปแบบหนึ่งของการเข้ารหัสข้อมูลที่อาศัยการสลับตำแหน่ง (Permutation) ของตัวอักษรหรือบิตข้อมูลตามกฎหรือกุญแจที่ตกลงกันไว้ โดยไม่เปลี่ยนค่าของตัวอักษรเหล่านั้น ทำให้ความถี่ของตัวอักษรในข้อความเข้ารหัสยังคงเหมือนเดิม

## ตัวอย่างในโลกความเป็นจริง

* สมมติว่าคุณต้องการส่งข้อความลับว่า `HELLO WORLD` ให้เพื่อนโดยใช้การเข้ารหัสแบบสลับตำแหน่ง (Transposition) ด้วยวิธี Rail Fence แบบ 2 แถว

เมื่อนำตัวอักษรมาเรียงสลับฟันปลา 2 แถว จะได้:
- แถวบน: `H . L . O . O . L`
- แถวล่าง: `. E . L . W . R . D`

เมื่ออ่านเรียงทีละแถวจะได้ข้อความเข้ารหัสว่า `HLOOL ELWRD` และเมื่อเพื่อนของคุณได้รับข้อความนี้และรู้กุญแจ (2 แถว) ก็สามารถจัดเรียงตำแหน่งกลับคืนมาเป็นข้อความต้นฉบับ `HELLO WORLD` ได้อย่างถูกต้อง
