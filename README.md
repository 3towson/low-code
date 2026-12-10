<div align="center">

# COD Risk Shield

**ระบบตรวจสอบความเสี่ยงลูกค้าเก็บเงินปลายทาง (COD) สำหรับร้านค้าออนไลน์**

ตรวจประวัติลูกค้าก่อนแพ็กสินค้า ลดพัสดุตีกลับ และลดค่าขนส่งที่เสียไปกับออเดอร์ที่ไม่มีใครรับ

<a href="https://play.google.com/store/apps/details?id=com.codcheck.app">
  <img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="80">
</a>

[ทดลองใช้บนเว็บ](https://3towson.github.io/low-code/) &nbsp;|&nbsp;
[วิดีโอแนะนำ](https://www.youtube.com/watch?v=jFHQhbDkFak) &nbsp;|&nbsp;
[นโยบายความเป็นส่วนตัว](https://3towson.github.io/low-code/privacy-policy.html) &nbsp;|&nbsp;
[ยื่นคัดค้านข้อมูล](https://3towson.github.io/low-code/dispute.html)

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com)
[![Deno](https://img.shields.io/badge/Deno-TypeScript-3178C6?style=flat-square&logo=deno&logoColor=white)](https://deno.com)
[![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev)
[![Android](https://img.shields.io/badge/Target%20SDK-36-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Tests](https://img.shields.io/badge/tests-246%20Flutter%20%7C%20160%2B%20backend-brightgreen?style=flat-square)](docs/TEST_REPORT.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

</div>

---

## วิดีโอแนะนำ

<div align="center">
  <a href="https://www.youtube.com/watch?v=jFHQhbDkFak">
    <img src="https://img.youtube.com/vi/jFHQhbDkFak/hqdefault.jpg" alt="วิดีโอแนะนำ COD Risk Shield" width="640">
  </a>
  <p><sub>คลิกที่ภาพเพื่อดูวิดีโอบน YouTube</sub></p>
</div>

## ภาพรวม

ร้านค้าออนไลน์ที่ส่งสินค้าแบบเก็บเงินปลายทางมักเจอลูกค้าปฏิเสธรับพัสดุ ติดต่อไม่ได้ หรือให้ที่อยู่ปลอม ทุกครั้งที่เกิดขึ้น ร้านต้องจ่ายค่าส่งทั้งขาไปและขากลับ และสินค้าค้างอยู่ระหว่างทางหลายวัน

COD Risk Shield ให้ร้านค้าตรวจเบอร์โทรของลูกค้าเทียบกับรายงานจากร้านค้าอื่นที่ผ่านการยืนยันตัวตนแล้ว ผลลัพธ์แบ่งเป็น 3 ระดับ (เขียว เหลือง แดง) พร้อมคำแนะนำว่าควรส่งตามปกติ ควรโทรยืนยันก่อน หรือควรให้ลูกค้าโอนเงินก่อน

ระบบออกแบบโดยยึดความเป็นส่วนตัวเป็นหลัก ไม่เก็บเบอร์โทรจริงและชื่อลูกค้า และเปิดช่องทางให้ผู้ถูกรายงานยื่นคัดค้านได้ สอดคล้องกับ พ.ร.บ. คุ้มครองข้อมูลส่วนบุคคล (PDPA), Google Play Data Safety และ Apple App Store Review Guidelines

### ช่องทางใช้งาน

| แพลตฟอร์ม | ช่องทาง |
| :--- | :--- |
| Android | [ดาวน์โหลดบน Google Play](https://play.google.com/store/apps/details?id=com.codcheck.app) |
| เว็บเบราว์เซอร์ | [3towson.github.io/low-code](https://3towson.github.io/low-code/) |
| iOS (15.0 ขึ้นไป) และ Windows | Build จากซอร์สโค้ด ดูหัวข้อ[เริ่มต้นพัฒนา](#เริ่มต้นพัฒนา) |

---

## สารบัญ

- [ฟีเจอร์หลัก](#ฟีเจอร์หลัก)
- [การประเมินระดับความเสี่ยง](#การประเมินระดับความเสี่ยง)
- [ความเป็นส่วนตัวและความปลอดภัย](#ความเป็นส่วนตัวและความปลอดภัย)
- [สถาปัตยกรรมระบบ](#สถาปัตยกรรมระบบ)
- [เทคโนโลยีที่ใช้](#เทคโนโลยีที่ใช้)
- [โครงสร้างโปรเจกต์](#โครงสร้างโปรเจกต์)
- [เริ่มต้นพัฒนา](#เริ่มต้นพัฒนา)
- [การทดสอบ](#การทดสอบ)
- [ความพร้อมสำหรับการเผยแพร่บน Store](#ความพร้อมสำหรับการเผยแพร่บน-store)
- [Deploy เว็บขึ้น GitHub Pages](#deploy-เว็บขึ้น-github-pages)
- [เอกสารเพิ่มเติม](#เอกสารเพิ่มเติม)
- [ติดต่อ](#ติดต่อ)
- [สัญญาอนุญาต](#สัญญาอนุญาต)

---

## ฟีเจอร์หลัก

### ตรวจความเสี่ยงลูกค้า

- ค้นหาด้วยเบอร์โทรโดยตรง (รองรับเลขไทย ขีด และช่องว่าง) หรือวางข้อความออเดอร์จากแชทลูกค้าทั้งก้อน
- แยกหลายออเดอร์ในข้อความเดียวและดึงเบอร์โทรออกมาด้วย Google Gemini หาก AI ใช้งานไม่ได้ ระบบจะสลับไปใช้ Regular Expression ให้ทันที
- ตรวจหลายออเดอร์พร้อมกันได้ในครั้งเดียว
- ผลลัพธ์แสดงระดับความเสี่ยง จำนวนครั้งและช่วงเวลาที่เคยถูกรายงาน พร้อมคำแนะนำการจัดส่ง
- ทดลองใช้ได้โดยไม่ต้องสมัคร (Guest) ตรวจได้ 20 ครั้งต่อวัน และใช้ AI ดึงข้อมูลจากข้อความได้ 5 ครั้งต่อวัน ต่อ IP

### รายงานลูกค้าพร้อมหลักฐาน

- ระบุเบอร์โทร แพลตฟอร์มที่ขาย สาเหตุ มูลค่าความเสียหาย และรายละเอียดเพิ่มเติม
- ต้องแนบรูปหลักฐาน 1 ถึง 3 รูป จัดเก็บใน Private Storage Bucket ที่ควบคุมสิทธิ์ด้วย Row Level Security
- ร้านเดียวกันรายงานเบอร์เดิมซ้ำภายใน 7 วันไม่ได้
- รายงานใหม่อยู่ในสถานะ `pending` และยังไม่มีผลต่อระดับความเสี่ยงจนกว่าแอดมินจะตรวจสอบ

### ยืนยันตัวตนร้านค้า (KYC)

- ร้านค้าต้องผ่าน KYC ก่อนจึงจะส่งรายงานได้ เพื่อป้องกันการรายงานเท็จและการกลั่นแกล้ง
- ข้อมูลที่ใช้ยื่น ได้แก่ ลิงก์หน้าร้าน หมวดหมู่สินค้า เบอร์ติดต่อร้าน และหลักฐานการขายหรือส่งพัสดุจริงมากกว่า 50 ออเดอร์
- แอดมินตรวจสอบและอนุมัติก่อนเปิดสิทธิ์การรายงาน

### ระบบแอดมินและการดูแลเนื้อหา

- แดชบอร์ดสำหรับอนุมัติหรือปฏิเสธรายงานและคำขอ KYC
- ระงับร้านค้าที่รายงานเท็จหรือละเมิดเงื่อนไข พร้อมเพิกถอนเซสชันทันที
- เมื่อปลดระงับ ร้านค้าจะกลับสู่สถานะเดิม (`status_before_suspend`) จึงข้ามขั้นตอน KYC ไม่ได้
- บันทึกการกระทำของแอดมินทุกขั้นตอนไว้ใน `admin_audit_logs` เพื่อตรวจสอบย้อนหลัง

### บัญชีผู้ใช้

- ลบบัญชีถาวรได้จากในแอป
- กู้คืนรหัสผ่าน 3 ขั้นตอนด้วยรหัส OTP 6 หลักทางอีเมล

### ประสบการณ์การใช้งาน

- สลับภาษาไทยและอังกฤษได้ทันที
- รองรับธีมสว่างและธีมมืด
- ดีไซน์ Material 3 แบบ Responsive ใช้งานได้ทั้งมือถือ แท็บเล็ต เดสก์ท็อป และเว็บ
- ฝังฟอนต์ Prompt ไว้ในแอป ตัวอักษรแสดงผลถูกต้องแม้เครือข่ายไม่เสถียร
- ถามยืนยันก่อนออกจากหน้าที่ยังมีข้อมูลกรอกค้างอยู่

---

## การประเมินระดับความเสี่ยง

ระดับความเสี่ยงคำนวณด้วย PostgreSQL function `get_risk_level` บน Supabase

| ระดับ | เงื่อนไข | คำแนะนำสำหรับร้านค้า |
| :---: | :--- | :--- |
| ![Green](https://img.shields.io/badge/GREEN-2ea44f?style=flat-square) | ไม่มีรายงานสถานะ `active` ภายใน 12 เดือนล่าสุด | ส่งได้ตามปกติ |
| ![Yellow](https://img.shields.io/badge/YELLOW-dbab09?style=flat-square) | มีรายงานที่นับอย่างน้อย 1 ครั้ง แต่ยังไม่เข้าเกณฑ์สีแดง | โทรหรือทักยืนยันออเดอร์กับลูกค้าก่อนแพ็กสินค้า |
| ![Red](https://img.shields.io/badge/RED-cf222e?style=flat-square) | ภายใน 90 วันล่าสุด มีรายงานจากร้านค้าต่างกันตั้งแต่ 2 ร้านขึ้นไป และแต่ละร้านมีอายุบัญชีอย่างน้อย 7 วัน ณ วันที่รายงาน | ไม่แนะนำให้ส่งแบบเก็บเงินปลายทาง ควรให้ลูกค้าโอนเงินก่อน |

**สาเหตุที่รายงานได้**

| รหัส | ความหมาย |
| :--- | :--- |
| `refused_delivery` | ปฏิเสธรับสินค้า หรือพัสดุตีกลับ |
| `unreachable` | ติดต่อไม่ได้ ปิดเครื่อง หรือบล็อกเบอร์ |
| `fake_address` | ที่อยู่ปลอมหรือไม่ถูกต้อง |
| `other` | อื่น ๆ (ระบุรายละเอียดเพิ่มเติมได้) |

**แพลตฟอร์มที่รองรับ:** Shopee, Lazada, TikTok, Facebook, LINE และอื่น ๆ

---

## ความเป็นส่วนตัวและความปลอดภัย

```mermaid
flowchart LR
    A["เบอร์โทรลูกค้า"] --> B["Normalize<br/>แปลงเลขไทย และ +66 เป็น 0<br/>ตรวจรูปแบบ ^0[689]\d{8}$"]
    B --> C["HMAC-SHA256<br/>ด้วย PHONE_HASH_SECRET<br/>(อยู่บนเซิร์ฟเวอร์เท่านั้น)"]
    C --> D[("cod_reports<br/>เก็บเฉพาะ phone_hash")]
    B --> E["แสดงผลแบบ Mask<br/>081-XXX-5678"]
```

1. **Hash ทางเดียว** เบอร์โทรถูกแปลงเป็น `phone_hash` ความยาว 64 ตัวอักษรด้วย HMAC-SHA256 บน Edge Function โดย Secret Key อยู่ฝั่งเซิร์ฟเวอร์เท่านั้น ฐานข้อมูลไม่มีเบอร์โทรจริง
2. **ไม่เก็บชื่อลูกค้า** คอลัมน์ `customer_name` เป็น `NULL` เสมอ ตามหลักการเก็บข้อมูลเท่าที่จำเป็น (Data Minimization)
3. **Row Level Security** แอปอ่านหรือเขียนตาราง `cod_reports` โดยตรงไม่ได้ ทุกคำขอต้องผ่าน Edge Function ที่ยืนยันตัวตนแล้ว
4. **Rate Limiting ใน PostgreSQL** จำกัดจำนวนคำขอรายนาทีและรายวัน แยกระหว่าง Guest (นับตาม IP) กับบัญชีร้านค้า เพื่อป้องกันการไล่ดึงข้อมูล
5. **ลบข้อมูลตามอายุโดยอัตโนมัติ** ฟังก์ชัน `purge-old-evidence` ทำงานทุกวันเวลา 03:00 น. (เวลาประเทศไทย) ผ่าน pg_cron และ pg_net โดยลบรูปหลักฐานที่เก่ากว่า 12 เดือน และรายงานที่เก่ากว่า 24 เดือน
6. **สิทธิ์ของเจ้าของข้อมูล** ผู้ถูกรายงานยื่นคัดค้านหรือขอลบข้อมูลได้ผ่าน [Public Dispute Portal](https://3towson.github.io/low-code/dispute.html) โดยไม่ต้องติดตั้งแอป

---

## สถาปัตยกรรมระบบ

```mermaid
flowchart TD
    subgraph Clients["Flutter App"]
        FlutterApp["Android (Target SDK 36) / iOS 15+<br/>Windows<br/>Web (GitHub Pages)"]
    end

    subgraph SupabasePlatform["Supabase"]
        subgraph EdgeLayer["Edge Functions (Deno / TypeScript)"]
            CheckFn["check-customer<br/>ตรวจประวัติและคำนวณความเสี่ยง"]
            ReportFn["report-customer<br/>บันทึกรายงานลูกค้า"]
            DeleteFn["delete-account<br/>ลบบัญชีผู้ใช้ถาวร"]
            PurgeFn["purge-old-evidence<br/>ลบหลักฐานและรายงานที่หมดอายุ"]
            SharedLib["_shared<br/>Normalize, HMAC, Gemini extraction"]
        end

        subgraph Database["PostgreSQL"]
            SellersTable[("sellers<br/>ร้านค้าและสถานะ KYC")]
            ReportsTable[("cod_reports<br/>เก็บเฉพาะ phone_hash")]
            AuditLogsTable[("admin_audit_logs<br/>ประวัติการทำงานของแอดมิน")]
            RateLimitTable[("rate_limits<br/>ควบคุมความถี่การเรียกใช้")]
            RiskRPC["RPC: get_risk_level()"]
            RLS{"Row Level Security"}
        end

        subgraph StorageLayer["Storage"]
            EvidenceBucket[("evidence<br/>Private bucket สำหรับรูปหลักฐาน")]
        end

        CronService["pg_cron + pg_net<br/>รันทุกวัน 03:00 น."]
        AuthService["Supabase Auth<br/>Email OTP / Email Verification"]
    end

    subgraph External["External Services"]
        GeminiAPI["Google Gemini API<br/>ดึงเบอร์โทรและแยกออเดอร์"]
    end

    FlutterApp -->|HTTPS| CheckFn
    FlutterApp -->|HTTPS| ReportFn
    FlutterApp -->|HTTPS| DeleteFn
    FlutterApp -->|Supabase SDK| AuthService
    FlutterApp -->|Signed Upload| EvidenceBucket

    CheckFn --> SharedLib
    ReportFn --> SharedLib
    SharedLib -->|AI Extraction| GeminiAPI
    CheckFn --> RateLimitTable
    CheckFn --> RiskRPC
    RiskRPC --> ReportsTable
    ReportFn --> RLS
    RLS --> ReportsTable
    AuthService --> SellersTable
    CronService -->|HTTP Trigger| PurgeFn
    PurgeFn --> EvidenceBucket
    PurgeFn --> ReportsTable
```

---

## เทคโนโลยีที่ใช้

| ส่วน | เทคโนโลยี |
| :--- | :--- |
| แอปพลิเคชัน | Flutter (Dart), Material 3 |
| Backend | Supabase: PostgreSQL, Auth, Storage และ Edge Functions (Deno / TypeScript) |
| AI | Google Gemini API พร้อม Regex fallback |
| งานตั้งเวลา | pg_cron, pg_net, Supabase Vault |
| เว็บ | Flutter Web บน GitHub Pages |

---

## โครงสร้างโปรเจกต์

```text
.
├── app/                        แอป Flutter (Android, iOS, Web, Windows)
│   ├── lib/
│   │   ├── pages/              หน้าจอหลัก: ตรวจความเสี่ยง, รายงานลูกค้า, เข้าสู่ระบบ,
│   │   │                       สมัครร้านค้า, กู้คืนรหัสผ่าน, แดชบอร์ดแอดมิน
│   │   ├── services/           เชื่อมต่อ Supabase: auth, check, report, KYC, evidence, admin
│   │   ├── widgets/            คอมโพเนนต์ที่ใช้ซ้ำ
│   │   ├── utils/              แยกออเดอร์, จัดรูปแบบเบอร์โทร, ตรวจความถูกต้องของข้อมูล
│   │   ├── localization/       ข้อความภาษาไทยและอังกฤษ
│   │   ├── theme.dart          ธีม Material 3 แบบสว่างและมืด
│   │   └── main.dart
│   ├── web/                    หน้าเว็บประกอบ: นโยบายความเป็นส่วนตัว, ข้อกำหนดการใช้งาน,
│   │                           คัดค้านข้อมูล, ลบบัญชี, ยืนยันอีเมล, ตั้งรหัสผ่านใหม่
│   ├── assets/                 ฟอนต์ Prompt และไอคอนแอป
│   └── test/                   Flutter unit และ widget tests
│
├── supabase/
│   ├── migrations/             SQL migrations 19 ไฟล์ (schema, RLS, risk level, KYC,
│   │                           rate limit, audit log, cron)
│   └── functions/
│       ├── _shared/            Normalize และ hash เบอร์โทร, ดึงข้อมูลด้วย Gemini
│       ├── check-customer/
│       ├── report-customer/
│       ├── delete-account/
│       └── purge-old-evidence/
│
├── scripts/                    สคริปต์ Deno: ตรวจการตั้งค่า, seed ข้อมูล, ทดสอบ backend,
│                               E2E test และ deploy เว็บ
├── tests/fixtures/             ข้อมูลออเดอร์ตัวอย่างสำหรับทดสอบ
└── docs/                       เอกสารเทคนิค รายงานผลทดสอบ และเอกสารสำหรับ Store review
```

---

## เริ่มต้นพัฒนา

### 1. สิ่งที่ต้องมี

- [Git](https://git-scm.com/)
- [Flutter SDK](https://docs.flutter.dev/get-started/install) ที่มาพร้อม Dart 3.13.4 ขึ้นไป (ตาม `app/pubspec.yaml`)
- [Deno](https://deno.com/) สำหรับสคริปต์และ Edge Functions
- [Supabase CLI](https://supabase.com/docs/guides/local-development/cli/getting-started)
- บัญชี [Supabase](https://supabase.com/) และ API key จาก [Google AI Studio](https://aistudio.google.com/)
- สำหรับ build Android: JDK 17 และ Android SDK (API 36)

### 2. ตั้งค่า Environment Variables

คัดลอกไฟล์ตัวอย่างไว้ที่ root ของโปรเจกต์

```bash
cp .env.example .env
```

แล้วกรอกค่าใน `.env`

```env
SUPABASE_PROJECT_REF=your_supabase_project_ref
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_gemini_model
TEST_USER_PASSWORD=your_test_user_password
PHONE_HASH_SECRET=your_secret_at_least_32_characters
```

สำหรับแอป Flutter ให้สร้างไฟล์ `app/.env.flutter`

```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key
```

> ไฟล์ `.env` ทั้งสองไฟล์มีค่าลับ ห้าม commit ขึ้น Git

### 3. ตั้งค่า Supabase

```bash
supabase link --project-ref your_supabase_project_ref
supabase db push
supabase secrets set PHONE_HASH_SECRET=... GEMINI_API_KEY=... GEMINI_MODEL=...
supabase functions deploy check-customer report-customer delete-account purge-old-evidence
```

งานล้างข้อมูลรายวันอ่าน `project_url` และ `service_role_key` จาก Supabase Vault ดูรายละเอียดใน `supabase/migrations/20261015000001_cron_schedule_vault.sql`

ตรวจว่าเชื่อมต่อ Supabase และ Gemini ได้

```bash
deno run --allow-net --allow-read --allow-env scripts/check_setup.ts
```

### 4. รันแอป

```bash
cd app
flutter pub get

flutter run -d chrome  --dart-define-from-file=.env.flutter   # เว็บ
flutter run -d android --dart-define-from-file=.env.flutter   # Android
flutter run -d windows --dart-define-from-file=.env.flutter   # Windows
```

### 5. Build สำหรับ Google Play

1. สร้าง Keystore และตั้งค่า `app/android/key.properties` ตาม [docs/STORE_BUILD_GUIDE.md](docs/STORE_BUILD_GUIDE.md)
2. Build Android App Bundle

```bash
cd app
flutter build appbundle --release --dart-define-from-file=.env.flutter
```

ไฟล์ที่ได้อยู่ที่ `app/build/app/outputs/bundle/release/app-release.aab`

### 6. สร้างบัญชีทดสอบสำหรับทีม Store Review

```bash
deno run --allow-net --allow-read --allow-env scripts/seed_reviewer_accounts.ts
```

---

## การทดสอบ

โปรเจกต์พัฒนาแบบ Test-Driven Development ครอบคลุมฐานข้อมูล Edge Functions ความปลอดภัย และหน้าจอแอป

```bash
# Flutter
cd app
flutter test
flutter analyze

# Shared functions ของ backend
deno test supabase/functions/_shared/

# End-to-end ผ่าน Edge Functions จริง
deno run --allow-net --allow-read --allow-env scripts/e2e_test.ts
```

| หมวดการทดสอบ | ขอบเขต | ผลลัพธ์ |
| :--- | :--- | :---: |
| Database และ Schema | Constraints, สถานะการยืนยัน, แพลตฟอร์ม, มูลค่าความเสียหาย, Audit log | 12/12 |
| Security และ RLS | กันไม่ให้แอปเข้าถึงตารางรายงานโดยตรง และกันรายงานซ้ำภายใน 7 วัน | 9/9 |
| Risk Engine | คำนวณระดับเขียว เหลือง แดง ตามช่วง 90 วันและ 12 เดือน | 10/10 |
| Normalization และ HMAC | แปลงเลขไทย, รูปแบบ +66, HMAC-SHA256 และการ Mask เบอร์ | 21/21 |
| AI Extraction และ Regex | แยกข้อความออเดอร์ด้วย Gemini และ Regex fallback | 29/29 |
| Edge Functions และ Rate Limit | `check-customer`, `report-customer`, `delete-account`, `purge-old-evidence` | 35/35 |
| Merchant KYC และ Moderation | ยื่น KYC, อนุมัติหรือปฏิเสธร้านค้า, ระงับร้านค้า, Anti-KYC Bypass | 25/25 |
| บัญชีและการกู้คืนรหัสผ่าน | ลบบัญชีถาวร, กู้คืนรหัสผ่าน 3 ขั้นตอน, Deep link | 30/30 |
| Flutter UI และ Widgets | CheckPanel, RiskCard, ReportForm, Settings, Localization, AdminDashboard | 246/246 |
| End-to-End | สมัครร้านค้า, KYC, ตรวจเบอร์, ส่งรายงาน และตรวจซ้ำ | 12/12 |

`flutter analyze` ไม่พบปัญหา รายละเอียดทั้งหมดอยู่ใน [docs/TEST_REPORT.md](docs/TEST_REPORT.md)

---

## ความพร้อมสำหรับการเผยแพร่บน Store

แอปเผยแพร่บน [Google Play](https://play.google.com/store/apps/details?id=com.codcheck.app) แล้ว ภายใต้ Package Name `com.codcheck.app`

| ข้อกำหนด | หัวข้อ | การดำเนินการ |
| :--- | :--- | :--- |
| Apple Guideline 5.1.1(viii) | Data Minimization | ไม่เก็บเบอร์โทรจริงและชื่อลูกค้า ใช้ HMAC-SHA256 ด้วย Secret Key ฝั่งเซิร์ฟเวอร์ และแสดงเบอร์แบบ Mask เสมอ |
| Apple Guideline 5.1.1(v) | Account Deletion | ลบบัญชีถาวรได้ในแอปผ่าน Edge Function โดยข้อมูลสถิติรวมยังถูกต้อง |
| Apple Guideline 1.2 | User-Generated Content | ร้านค้าต้องผ่าน KYC, รายงานต้องผ่านการตรวจของแอดมิน และระงับร้านที่ทำผิดได้ |
| Google Play Target API | Target SDK 36 (Android 16) | ตั้งค่าไว้ใน `app/android/app/build.gradle.kts` |
| Google Play Data Safety | Data Safety Section | สรุปประเภทข้อมูลและการเข้ารหัสไว้ใน [docs/STORE_PRIVACY_DATA_SAFETY.md](docs/STORE_PRIVACY_DATA_SAFETY.md) |
| Reviewer Access | Demo Accounts | `scripts/seed_reviewer_accounts.ts` สร้างบัญชีพร้อมทดสอบสำหรับทีม Review |

---

## Deploy เว็บขึ้น GitHub Pages

```powershell
./scripts/deploy_web.ps1
```

สคริปต์จะ

1. Build Flutter Web ด้วย `--base-href "/low-code/"` และโหลดค่าจาก `.env.flutter`
2. Push ไฟล์ที่ build แล้วไปยัง branch `gh-pages`
3. เว็บพร้อมใช้งานที่ [3towson.github.io/low-code](https://3towson.github.io/low-code/)

---

## เอกสารเพิ่มเติม

| เอกสาร | เนื้อหา |
| :--- | :--- |
| [PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) | ขอบเขตและข้อกำหนดทางเทคนิคของระบบ |
| [TEST_REPORT.md](docs/TEST_REPORT.md) | ผลการทดสอบทั้งหมดโดยละเอียด |
| [STORE_BUILD_GUIDE.md](docs/STORE_BUILD_GUIDE.md) | ขั้นตอน build AAB และ IPA สำหรับ Store |
| [STORE_PRIVACY_DATA_SAFETY.md](docs/STORE_PRIVACY_DATA_SAFETY.md) | ข้อมูลสำหรับแบบฟอร์ม Data Safety และ Privacy |
| [GOOGLE_PLAY_REVIEW_NOTES.md](docs/GOOGLE_PLAY_REVIEW_NOTES.md) | ข้อมูลชี้แจงสำหรับทีม Google Play Review |
| [APPLE_REVIEW_NOTES.md](docs/APPLE_REVIEW_NOTES.md) | ข้อมูลชี้แจงสำหรับทีม Apple Review |

---

## ติดต่อ

- อีเมลฝ่ายสนับสนุน: [codriskshield.support@gmail.com](mailto:codriskshield.support@gmail.com)
- ยื่นคัดค้านหรือขอลบข้อมูล: [Public Dispute Portal](https://3towson.github.io/low-code/dispute.html)
- [นโยบายความเป็นส่วนตัว](https://3towson.github.io/low-code/privacy-policy.html) และ [ข้อกำหนดการใช้งาน](https://3towson.github.io/low-code/terms.html)

---

## สัญญาอนุญาต

เผยแพร่ภายใต้ [MIT License](LICENSE)
