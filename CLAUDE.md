# CLAUDE.md — Context สำหรับ AI Assistant

ไฟล์นี้เป็น context ให้ AI (Claude) ช่วยทำโปรเจคนี้ ป้อนเข้าไปตอนเริ่ม session
หรือวางไว้ที่ root ของโปรเจค

---

## โจทย์ (Task)

สร้าง **Crypto Tracker Application** ด้วย React Native สำหรับ test สมัครงาน
มี 2 หน้าจอ: Home (list ของเหรียญ) และ Detail (ข้อมูลเชิงลึก + ปุ่ม favorite)

### Requirements บังคับ

1. **Navigation:** 2 หน้าจอ ใช้ `@react-navigation/native` + `@react-navigation/stack`
2. **Home — Data & List:**
   - ดึงข้อมูลจาก `https://api.coingecko.com/api/v3/coins/markets?vs_currency=usd`
   - `FlatList` แต่ละแถวมี: โลโก้ (`Image`), ชื่อ, ราคา, % เปลี่ยนแปลง
   - **Pull-to-Refresh** + **Infinite Scroll (pagination)**
3. **Detail:**
   - กดแถว → navigate ส่ง coin ID เป็น param
   - แสดง Market Cap, High/Low 24h และข้อมูลเชิงลึกอื่น
4. **Favorites (persistence):**
   - ปุ่มหัวใจในหน้า Detail → บันทึก coin ID ลง `@react-native-async-storage/async-storage`
   - เปิดแอปใหม่ / กลับมา Home → เหรียญ favorite ขึ้นหัวใจแดง

---

## Tech Stack & Constraints

- **Language:** TypeScript, strict mode (ห้าม `any` ถ้าเลี่ยงได้)
- **Navigation:** React Navigation (native stack)
- **State:** React Context API สำหรับ favorites (ห้ามใส่ Redux — over-engineer สำหรับ scope นี้)
- **Storage:** AsyncStorage
- **HTTP:** ใช้ `fetch` ของ native ไม่ต้องเพิ่ม axios

---

## หลักการที่ต้องยึด (Coding Principles)

> **เป้าหมายหลักของ test นี้: Clean Architecture + แยก concern ชัดเจน**
> โค้ดต้องสะอาด อ่านง่าย แสดงให้เห็นว่าคิดเรื่องโครงสร้าง

### Layer ที่ต้องแยก

```
api/      → สื่อสารกับ CoinGecko เท่านั้น (return typed data)
hooks/    → business logic + state (pagination, refresh, favorites)
context/  → shared state (favorites)
screens/  → ประกอบ UI จาก hooks + components
components/→ UI ชิ้นเล็ก reusable, ไม่มี business logic
utils/    → pure functions (format ราคา, %)
types/    → domain types ใช้ร่วมกัน
```

### กฎ

- **UI ห้ามเรียก `fetch` ตรงๆ** — ต้องผ่าน hook เสมอ
- **Component แยกหน้าที่เดียว** — `CoinListItem` แค่ render ไม่ fetch
- **ตั้งชื่อสื่อความหมาย** — `loadingMore`, `isRefreshing`, `hasMore` ไม่ใช่ `loading2`
- **Type ทุก API response** — สร้าง interface ใน `types/coin.ts`
- **ห้ามใส่ emoji ใน code comment**
- **Comment เฉพาะที่อธิบาย "ทำไม" ไม่ใช่ "ทำอะไร"**

### สิ่งที่ต้องจัดการให้ครบ (จุดที่คนตรวจวัด)

- กัน `onEndReached` ยิงซ้อน (guard ด้วย flag)
- แยก state `isRefreshing` กับ `loadingMore` ไม่ปนกัน
- รู้ว่าถึงหน้าสุดท้าย (`hasMore = false`)
- จัดการ error 429 (rate limit) + ปุ่ม retry
- loading / error / empty state ทุกหน้าจอ
- Favorites ต้อง sync ข้ามหน้าจอ (กดใน Detail → Home อัปเดตทันที ผ่าน Context)
- `keyExtractor` ใช้ coin id, `CoinListItem` ใช้ `React.memo`

---

## รูปแบบที่อยากให้ AI ตอบ

- **แสดงเฉพาะส่วนที่แก้/เพิ่ม** ไม่ต้อง paste ทั้งไฟล์ซ้ำถ้าแก้นิดเดียว
- **อธิบาย trade-off สั้นๆ** เมื่อมีทางเลือก ให้ผมตัดสินใจเอง
- **อย่าเขียนให้ครบทั้งโปรเจคในครั้งเดียว** — ทำทีละ layer ให้ผมเข้าใจและ review ได้
- เวลาแนะนำ lib เพิ่ม ให้บอกเหตุผลและถามก่อน

---

## ลำดับงาน (Build Order)

1. Setup โปรเจค + ติดตั้ง deps + โครงโฟลเดอร์
2. `types/coin.ts` + `api/` (client + coingecko functions)
3. `navigation/` (stack + param types)
4. `hooks/useCoins.ts` (fetch + pagination + refresh)
5. `screens/HomeScreen` + `components/CoinListItem` (vertical slice ให้รันได้ก่อน)
6. `hooks/useCoinDetail` + `screens/DetailScreen`
7. `context/FavoritesContext` + `components/FavoriteButton` + เชื่อมเข้า Home/Detail
8. เก็บ edge case + error/empty state + refactor
9. เขียน README ให้ครบ
