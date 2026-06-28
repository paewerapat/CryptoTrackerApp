# Crypto Tracker Application

แอปพลิเคชันติดตามราคาเหรียญคริปโต สร้างด้วย React Native + TypeScript
ดึงข้อมูลแบบ real-time จาก CoinGecko API พร้อมระบบ Favorites ที่บันทึกลงเครื่อง

---

## Features

- **Home (List):** แสดงรายชื่อเหรียญด้วย `FlatList` (โลโก้, ชื่อ, ราคา, % เปลี่ยนแปลง 24h)
- **Pull-to-Refresh:** ลากหน้าจอลงเพื่อโหลดข้อมูลใหม่
- **Infinite Scroll:** โหลดเหรียญเพิ่มอัตโนมัติเมื่อเลื่อนถึงล่างสุด (pagination)
- **Detail:** ข้อมูลเชิงลึก — Market Cap, High/Low 24h, ranking ฯลฯ
- **Favorites:** กดหัวใจในหน้า Detail เพื่อบันทึก เหรียญที่บันทึกจะขึ้นหัวใจแดงในหน้า Home และคงอยู่หลังปิด-เปิดแอป (AsyncStorage)

---

## Tech Stack

| ส่วน              | เทคโนโลยี                                             |
| ----------------- | ----------------------------------------------------- |
| Framework         | React Native                                          |
| Language          | TypeScript (strict mode)                              |
| Navigation        | `@react-navigation/native`, `@react-navigation/stack` |
| Persistence       | `@react-native-async-storage/async-storage`           |
| State (Favorites) | React Context API                                     |
| Data Source       | [CoinGecko API](https://www.coingecko.com/en/api)     |

---

## Getting Started

> ต้องมี Node.js ≥ 18 และ environment สำหรับ React Native ([ดูคู่มือ](https://reactnative.dev/docs/environment-setup))

```bash
# 1. ติดตั้ง dependencies
npm install

# 2. (iOS) ติดตั้ง pods
cd ios && pod install && cd ..

# 3. รัน
npm run ios       # หรือ
npm run android
```

ไม่ต้องตั้งค่า API key — CoinGecko public endpoint ใช้ได้เลย

---

## Project Structure

```
src/
├── api/
│   ├── client.ts            # base fetch wrapper + error handling
│   └── coingecko.ts         # API functions (getCoins, getCoinDetail)
├── navigation/
│   ├── AppNavigator.tsx     # Stack navigator
│   └── types.ts             # navigation param types
├── screens/
│   ├── HomeScreen.tsx
│   └── DetailScreen.tsx
├── components/
│   ├── CoinListItem.tsx     # row component (memoized)
│   ├── FavoriteButton.tsx
│   ├── ListFooter.tsx       # loading spinner ตอน load more
│   └── ErrorView.tsx        # error + retry UI
├── context/
│   └── FavoritesContext.tsx # favorites state + AsyncStorage sync
├── hooks/
│   ├── useCoins.ts          # fetch + pagination + refresh logic
│   └── useCoinDetail.ts
├── types/
│   └── coin.ts              # domain types
└── utils/
    └── format.ts            # format ราคา, %, market cap
```

แนวคิด: แยกเป็น layer ชัดเจน — **api** (สื่อสารกับภายนอก) → **hooks** (business logic / state) → **screens & components** (UI) โดย UI ไม่รู้จัก fetch โดยตรง เรียกผ่าน hook เท่านั้น

---

## Architecture Decisions

ส่วนนี้อธิบายเหตุผลเบื้องหลังการตัดสินใจ (ไว้ใช้ตอบตอนสัมภาษณ์)

### 1. ทำไมใช้ Context สำหรับ Favorites ไม่ใช่ Redux

Scope ของ shared state มีแค่ list ของ favorite IDs ก้อนเดียว การใช้ Redux จะ over-engineer
Context + custom hook (`useFavorites`) เพียงพอและอ่านง่ายกว่า
_ถ้า app โตขึ้น_ (มี user, settings, หลาย domain) จะย้ายไป Zustand/Redux Toolkit

### 2. AsyncStorage เป็น source of truth

โหลด favorites เข้า Context ครั้งเดียวตอน app start ทุกการ toggle จะอัปเดต
ทั้ง state (สำหรับ re-render ทันที) และ AsyncStorage (สำหรับ persist) พร้อมกันแบบ optimistic
→ ทำให้หัวใจ sync ทุกหน้าจอทันที โดยไม่ต้อง re-read storage

### 3. ส่งแค่ `coinId` ผ่าน navigation

หน้า Detail fetch ข้อมูลเองจาก ID เพื่อให้ได้ข้อมูล fresh และครบ (detail endpoint
มี field มากกว่า list) แลกกับการมี loading state เพิ่มหนึ่งจุด ซึ่งจัดการไว้แล้ว

### 4. การแยก fetch logic ออกเป็น hook

`useCoins` ครอบ logic ทั้งหมดของ list (page, hasMore, refreshing, loadingMore,
error) ทำให้ `HomeScreen` เหลือแค่ประกอบ UI — ทดสอบ logic แยกได้ และ reuse ได้

---

## Edge Cases ที่จัดการไว้

- **กัน fetch ซ้อน:** `onEndReached` ยิงรัว → guard ด้วย flag `loadingMore` / `refreshing`
- **หน้าสุดท้าย:** หยุดยิงเมื่อ API คืนน้อยกว่า `per_page` (`hasMore = false`)
- **Rate limit (429):** CoinGecko free tier จำกัด → แสดง error พร้อมปุ่ม retry
- **รูปโหลดไม่ขึ้น:** มี fallback / placeholder
- **Empty & error state:** ทั้งหน้า Home และ Detail มี UI แยกชัด ไม่ค้างหน้าขาว

---

## สิ่งที่จะทำต่อถ้ามีเวลา (Out of Scope)

- Unit test สำหรับ `useCoins` และ `FavoritesContext` ด้วย React Native Testing Library
- หน้า Favorites แยก (filter เฉพาะที่บันทึก)
- กราฟราคาในหน้า Detail (sparkline)
- Debounce / cache layer ลดการเรียก API
- Dark mode
