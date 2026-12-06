# JOYSTAY MASTER CONTEXT

> **Luôn đọc và cập nhật file này trước/sau mỗi lần làm việc lớn.**

---

## 1. Tổng quan dự án

**Joystay PMS** — Property Management System cho Joystay Boutique Homestay  
**URL production**: https://joystay-pms.vercel.app/  
**Stack**: Next.js 14 (App Router) + Prisma + PostgreSQL + Tailwind CSS  
**Deploy**: Vercel  
**Repo**: `c:\Users\PC\joystay-pms` | branch `main`

---

## 2. Các phòng hiện có

| Phòng | ID DB | Diện tích | Giá ngày thường | Giá cuối tuần |
|-------|-------|-----------|-----------------|---------------|
| The Matcha Bath Loft | (seed: 401) | ~50 m² | 1,490,000 đ | 1,590,000 đ |
| (thêm phòng qua Settings → Thêm phòng mới) | | | | |

---

## 3. Kiến trúc code

```
src/
├── app/
│   ├── layout.tsx          — Root layout: Sidebar (desktop) + BottomNav (mobile) + pb-16 md:pb-0
│   ├── globals.css         — Gantt cell CSS, badge styles, scrollbar
│   ├── page.tsx            — Dashboard: GanttCalendar + BookingForm
│   ├── bookings/page.tsx   — Danh sách booking: card (mobile) / table (desktop)
│   ├── revenue/page.tsx    — Báo cáo doanh thu theo tháng/phòng/kênh
│   ├── attendance/page.tsx — Chấm công cô giúp việc (75k/tiếng, max 24h/ngày)
│   ├── settings/page.tsx   — Channel Manager: iCal import/export, giá phòng, tạo phòng
│   └── api/
│       ├── bookings/       — GET/POST/PUT/DELETE bookings
│       ├── rooms/          — GET/POST/PATCH rooms
│       ├── revenue/        — GET revenue stats
│       ├── shifts/         — GET/POST/DELETE attendance shifts
│       ├── ical/sync/      — POST: sync Airbnb/Booking.com/Agoda/Traveloka → DB
│       ├── ical/export/    — GET [roomId].ics: export lịch phòng ra iCal
│       └── availability/   — GET: check available rooms for date range
├── components/
│   ├── layout/
│   │   ├── Sidebar.tsx     — Desktop sidebar (hidden md:flex), nav + booking sources legend
│   │   ├── BottomNav.tsx   — Mobile bottom nav bar (flex md:hidden), 5 items
│   │   └── Header.tsx      — Page header responsive: title truncate, subtitle hidden <sm
│   ├── calendar/
│   │   └── GanttCalendar.tsx — Gantt 30 ngày, sticky room label, booking blocks clickable
│   └── bookings/
│       └── BookingForm.tsx — Modal: bottom sheet mobile (rounded-t-2xl), centered desktop
├── lib/
│   ├── prisma.ts           — Prisma client singleton
│   └── utils.ts            — nightCount(), formatPrice()
└── types/index.ts          — Booking, Room, SOURCE_META, STATUS_META, calcAutoPrice
```

---

## 4. Database (Prisma)

**Models**: `Room`, `Booking`, `Shift`

**Room fields**: `id, name, size, pricePerNight, weekendPricePerNight, icalUrl (Airbnb), bookingIcalUrl, agodaIcalUrl, travelokaIcalUrl`

**Booking fields**: `id, roomId, guestName, checkIn, checkOut, source (AIRBNB/DIRECT/OFFLINE), status (CONFIRMED/PENDING/CANCELLED), totalPrice, notes, externalId`

**Shift fields**: `id, workDate, hours, note` — chấm công cô giúp việc

---

## 5. Business Logic quan trọng

- **Giá tự tính**: `calcAutoPrice()` trong `types/index.ts` — tính theo ngày thường vs cuối tuần (T6-T7), Airbnb trừ 3% commission
- **iCal sync**: Import từ Airbnb/Booking.com/Agoda/Traveloka, mapping source → `AIRBNB` hoặc `DIRECT` hoặc `OFFLINE`
- **iCal export**: Endpoint `/api/ical/[roomId].ics` → guest calendar view
- **Chấm công**: Click = +1h, giữ 600ms = xoá ngày, rate 75,000đ/tiếng

---

## 6. Responsive / Mobile Design (cập nhật 2026-11-05)

**Breakpoint**: `md` = 768px (Tailwind default)

| Component | Mobile (<md) | Desktop (≥md) |
|-----------|-------------|----------------|
| Sidebar | `hidden` | `flex flex-col w-60` |
| BottomNav | `flex` (fixed bottom) | `hidden` |
| Main padding | `pb-16` (tránh BottomNav) | `pb-0` |
| Header subtitle | `hidden` | `block` |
| New Booking btn | icon only | icon + text |
| Bookings view | Card list | Table 8 cột |
| BookingForm | Bottom sheet (rounded-t-2xl, từ dưới lên) | Centered dialog |
| GanttCalendar | Horizontal scroll, toolbar compact | Full toolbar |

---

## 7. Các kênh đặt phòng

| Source | Label | Màu | iCal |
|--------|-------|-----|------|
| AIRBNB | Airbnb | rose/đỏ | Import từ Airbnb |
| DIRECT | Direct | blue/xanh | Booking.com iCal |
| OFFLINE | Offline/Zalo | emerald/xanh lá | Agoda, Traveloka, manual |

---

## 8. Lịch sử thay đổi lớn

| Ngày | Thay đổi |
|------|----------|
| 2026-11-05 | Mobile responsive: BottomNav, Sidebar hidden mobile, card view bookings, bottom sheet form |
| (trước) | Thêm iCal sync Booking.com, Agoda, Traveloka |
| (trước) | Thêm trang Revenue, Attendance |
| (trước) | Thêm create-room API + form |
| (trước) | Seed phòng The Matcha Bath Loft |

## 18/11/2026 – Agoda double booking (phòng 201)
- Nguyên nhân: Agoda (Calendar connections) chỉ nhập iCal của Airbnb cho từng phòng, KHÔNG nhập lịch PMS → booking trực tiếp (DIRECT) và Booking.com không bao giờ đóng phòng trên Agoda. Khang (DIRECT 201, 18–23/11) không chặn Agoda → JINGHAO SUN (Agoda 1799506598, 18–19/11) đặt trùng.
- Mapping Agoda room type ↔ phòng: 1600768859 Superior Queen = 301 Tropical · 1600768860 Queen Room = 101 Cozy · 1600768861 Deluxe Queen = 201 Midnight · 1600768862 Deluxe King = 202 Pop Art · 1600768863 Deluxe studio = 302 Parisian (đang nhập iCal listing B&W 1638422674685971390, không phải listing Parisian chính) · 1651287359 Suite Loft = 401 Matcha.
- Đã đóng tay trên Agoda: 201 19–22/11 & 31/12–2/1; 202 20–22/11; 101 24–26/12 & 31/12–2/1; 301 31/12–2/1.
- Agoda từ chối link iCal PMS ("Invalid calendar"). Đã thêm chế độ ?plain=1 cho /ical/<roomId>.ics (ASCII, giống Airbnb) – commit e45c2ae – để thử nhập lại.
- 18/11 23:00: Agoda phòng 1600768863 (302 Parisian) đã thêm lịch "Airbnb Parisian" (listing chính 1806587025194224911), giữ thêm lịch B&W cho tới khi gỡ listing B&W. PMS 302 đã đọc đúng listing Parisian chính. Booking.com chưa kiểm tra (phiên đăng nhập hết hạn).
- 18/11 23:15: Đã thử: Agoda NHẬN link iCal công khai của Google Calendar (đã xoá lịch thử). Giải pháp không cần máy tính: Apps Script "Joystay – Lịch PMS cho Agoda" (tài khoản hung251197@gmail.com) mỗi 15 phút chép lịch PMS (/ical/<roomId>.ics?plain=1, không tên khách) vào 6 Google Calendar công khai "Joystay PMS – <phòng>", Agoda nhập các link .ics đó. Chờ chủ bấm Run setup() + cấp quyền, sau đó dán 6 link vào Agoda Calendar connections.
- JINGHAO (Agoda 1799506598) đã chuyển sang 202 Pop Art trong PMS (Khang ở 201).
- 18/11 23:16: XONG cầu lịch. Apps Script đã chạy setup() (trigger sync mỗi 15 phút). 6 lịch Google "Joystay PMS – <phòng>" đã gắn vào 6 room type Agoda với tên "Joystay PMS", cả 6 đồng bộ thành công. Agoda giờ đọc: Airbnb + Joystay PMS (302 thêm Airbnb Parisian). Các ngày đóng tay hôm nay (Closed) vẫn giữ – nếu huỷ booking phải mở tay lại.
- PMS /settings giờ hiện "Lịch cho Agoda (Google)" từng phòng + giờ đồng bộ gần nhất (AppSetting agoda_gcal:<roomId>, gcal_bridge_seen ghi khi Apps Script đọc ?plain=1). JoyBot gcalBridgeTick cảnh báo Telegram nếu quá 1 tiếng không đồng bộ.

## 21/11/2026
- Autopilot marketing (JoyBot /autopilot) TẠM TẮT — trả 503; bật lại: biến AUTOPILOT_ENABLED=1 trên Railway. Claude API giờ chỉ dùng cho JoyBot chat (claude-sonnet-5-5).
- Khoá bãi xe TTLock "cửa bãi xe" S534_0d811e, lockId 36788936 → thêm vào cửa chung (Parking · Cửa bãi xe): khách dùng CÙNG mã 4 số với cửa nhà/cổng/phòng. auditCodes mỗi giờ tự thêm mã bãi xe cho booking đã cấp mã trước đó. Nếu Railway có ENTRANCE_LOCKS_JSON thì phải thêm khoá này vào biến.
- Giá Airbnb: 401 Matcha đang có khuyến mãi chỗ ở mới 20%, 202 Pop Art có ưu đãi phút chót 7% → giá gốc đặt trên Airbnb = giá muốn khách thấy ÷ (1 − %giảm).

## 22/11/2026
- Neon (database PMS, project "joystau", gói Free 100 CU-giờ/tháng) báo 80% → đã gom việc JoyBot gọi PMS vào "cửa sổ" :00/:30 (OTA_SYNC_MINUTES=30 trên Railway), cache CDN lịch iCal 10', Apps Script cầu lịch Agoda chạy mỗi giờ. Nếu vẫn chạm 100% → nâng gói Launch (~10 USD/tháng).
- Khoá bãi xe là TUỲ CHỌN: không cấp được thì bỏ qua, vẫn cấp cửa nhà/cổng/phòng.
- Cùng khách đặt nhiều phòng (cùng 4 số cuối ĐT): mã ở cửa chung được gia hạn tới ngày trả muộn nhất và dùng chung.
- Chủ chỉnh tay thời hạn mã trong app TTLock → bot KHÔNG sửa lại (bot ghi nhớ thời hạn nó đặt ở KV code_period:<lockId>:<pwdId>; khác đi = chủ chỉnh tay). Booking huỷ thì bot vẫn xoá mã.
- Booking sát giờ (cùng ngày) được cấp mã ở cửa sổ :00/:30 kế tiếp (trễ tối đa ~30').
- Agoda thanh toán bằng thẻ ảo UPC (mỗi booking 1 thẻ, quẹt được sau ngày trả phòng, giữ 150 ngày). Joystay CHƯA có máy POS → chưa thu được. Trang Payout báo "Unable to edit" dù là Admin. 22/11 21:42 đã gửi yêu cầu (Need Help → Contact Agoda → Payments/finance, booking 1799167776) xin chuyển sang chuyển khoản ngân hàng công ty; liên hệ booking@joystay.vn / 0854777730. Chờ Agoda phản hồi qua email.

### 25/11/2026 – Sửa listing Matcha 401
- Airbnb 1810972334753350554: loại hình cho thuê đổi Phòng → Toàn bộ nhà (căn hộ, cả tầng 4 riêng, chỉ chung cửa vào nhà).
- Tiện nghi: bỏ "đỗ xe miễn phí trong khuôn viên" và "đỗ xe ngoài khuôn viên có thu phí"; giữ "đỗ xe miễn phí gần đó"; ghi rõ "bãi xe riêng miễn phí cách ~50 m" ở mục Tiện nghi khách có quyền sử dụng.
- Giá thống nhất 1.450.000đ/đêm (chủ chốt lại tối 25/11, khuyến mãi áp sau): PMS 401 pricePerNight = weekend = 1.450.000 (đã xoá giá áp riêng 25–30/11); Agoda Matcha 1–31/12 = 1.450.000 (sell inclusive).
- Còn lại: team sửa poster (1.49M) + bài Facebook về 1.450.000đ.

### 29/11/2026 – Review Airbnb + listing
- Đã trả lời công khai 5 review: Larry 5★ (201), Lieu 4★ (101 – chăn có mùi, hứa sấy kỹ + kiểm tra mùi trước khi trải giường), Kate 5★, Donald 5★ (101), Myron 3★ (301 – lối vào chung với cửa hàng tầng trệt).
- Thêm câu "Shared entrance: ground floor is a local shop…" vào mục "Các thông tin khác cần lưu ý" của cả 7 listing Airbnb (Matcha thêm "Stairs only").
- Parisian và Matcha trước đó để trống mục này (thiếu khối lưu ý chuẩn: cầu thang, đối diện trường học, gửi CCCD, cấm hút thuốc).
- Agoda: đã chuyển sang nhận tiền bằng chuyển khoản ngân hàng (không còn UPC), thanh toán 30 ngày sau check-out.

### 03/12/2026 – Doanh thu T11 (sổ Google Sheet "Sổ Quản lý Lưu trú Theo Tháng")
- T11 = 75.666.685đ: Airbnb 71.352.714 (khớp báo cáo thu nhập T11, ghi theo ngày chi trả) + Booking.com 2.448.000 (giá 2.880.000 - hoa hồng 432.000) + Agoda 1.865.971 (base rate).
- Giảm trừ Airbnb T11: Hugh Nguyen -10.107.390 (rút ngắn), Louise Patterson -1.690.000 (khách đòi trả phòng). Cierra Merz -2.757.543 Airbnb trừ 02/12 → ghi vào khối T12.
- Airbnb T11 chi trả vào 2 tài khoản: TK công ty 36,8tr và TK cá nhân 34,5tr; Agoda cũng đang trả về TK cá nhân. Cần chuyển hết về TK công ty để xuất hóa đơn.
- Airbnb: đã sửa địa chỉ đăng ký doanh nghiệp theo GPKD (382/23 NTMK, P. Bàn Cờ), chờ xác minh. Booking: địa chỉ chỗ nghỉ vẫn 245/43F Nguyễn Trãi – cần liên hệ Booking sửa.

### 06/12/2026 — Đổi bãi gửi xe sang 382/8
- Bãi gửi xe máy mới: 382/8 Nguyễn Thị Minh Khai — cửa sắt ngay cạnh quán cà phê Darkside (thay 382/27). Khoá cửa bãi xe = TTLock "cửa bãi xe" S534_0d811e (lockId 36788936), bộ phát "bai xe" (wifi Darkside) đang trực tuyến.
- Đã đổi: poster public/guide/parking.jpg (trang lưu trú khách), dòng gửi xe trong trang /s/[token], system prompt JoyBot, tin mã cửa gửi khách (guestCodeMessage) thêm dòng gửi xe + "cùng mã + #".
- Mã dùng chung: đã chạy sẵn từ 21/11 — cùng 1 mã 4 số cho bãi xe + cửa nhà + cổng trong + cửa phòng (kiểm tra 06/12: các booking đã cấp mã đều có đủ 4 cửa, cùng 1 mã).
