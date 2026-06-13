# User Guide — Sign Up, Login & Number Lookup

Yeh document **end user / mobile app developer** ke liye hai. Isme account banana, login karna, aur phone number lookup ka poora flow explain kiya gaya hai.

---

## Quick Info

| Item | Detail |
|------|--------|
| **API Base URL** | `https://osint.examsaathi.site` |
| **Auth Type** | JWT Bearer Token |
| **Token Validity** | 24 hours |
| **New User Free Credits** | 3 credits |
| **Phone Lookup Cost** | 1 credit (sirf jab data mile) |

---

## Step-by-Step User Flow

```
1. Sign Up  →  Account banao + token lo
2. Login    →  (optional) Dobara login karo
3. Profile  →  Credits check karo
4. Lookup   →  Phone number search karo
5. History  →  Purani searches dekho
```

---

## 1. Sign Up (Naya Account)

Naye user ko automatically **3 free credits** milte hain.

### Request

```
POST /auth/signup
Content-Type: application/json
```

**Body:**
```json
{
  "email": "user@example.com",
  "password": "apnaStrongPassword123"
}
```

### Success Response (201)

```json
{
  "ok": "true",
  "user_id": "665f1a2b3c4d5e6f7a8b9c0d",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "credits": "3"
}
```

### Errors

| Status | Message | Matlab |
|--------|---------|--------|
| `400` | `Email already registered` | Yeh email pehle se registered hai — Login use karein |

### Important

- Sign up ke baad **turant `access_token` milta hai** — alag se login ki zaroorat nahi (lekin baad mein login kar sakte ho).
- Token ko app mein **secure storage** mein save karein (SharedPreferences / Keychain / SecureStore).
- Koi web signup page nahi hai — yeh API mobile app ke liye hai.

---

## 2. Login (Existing User)

Agar token expire ho gaya ho ya naye device par app kholi ho.

### Request

```
POST /auth/login
Content-Type: application/json
```

**Body:**
```json
{
  "email": "user@example.com",
  "password": "apnaStrongPassword123"
}
```

### Success Response (200)

```json
{
  "ok": "true",
  "user_id": "665f1a2b3c4d5e6f7a8b9c0d",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "credits": "99"
}
```

### Errors

| Status | Message | Matlab |
|--------|---------|--------|
| `401` | `Invalid credentials` | Email ya password galat hai |

### Logout

Server par **logout API nahi hai**. App mein sirf saved token delete karein:

```
localStorage / SecureStorage se access_token hatao
```

---

## 3. Profile & Credits Check

Login ke baad user ki details aur bache hue credits dekhne ke liye.

### Request

```
GET /auth/me
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Success Response (200)

```json
{
  "email": "user@example.com",
  "credits": "99",
  "created_at": "2024-06-01T10:30:00"
}
```

### Errors

| Status | Matlab |
|--------|--------|
| `401` | Token missing, invalid, ya expire |
| `404` | User account nahi mila |

---

## 4. Phone Number Lookup

Yeh main feature hai — kisi bhi 10-digit Indian mobile number ki OSINT search.

### Request

```
POST /lookup/phone
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Body:**
```json
{
  "query": "9876543210"
}
```

> **Note:** Body mein field ka naam `query` hai, `phone` nahi.

### Success — Data Mila (`data_found: "true"`)

```json
{
  "ok": "true",
  "type": "phone",
  "data": [
    {
      "id": "123456789012",
      "mobile": "9876543210",
      "name": "John Doe",
      "father_name": "Father Name",
      "address": "Full Address",
      "alt_mobile": "",
      "circle": "AIRTEL",
      "id_number": "123456789012",
      "email": ""
    }
  ],
  "credits_left": "98",
  "data_found": "true"
}
```

### Success — Koi Record Nahi (`data_found: "false"`)

```json
{
  "ok": "true",
  "type": "phone",
  "data": {
    "message": "No records found"
  },
  "credits_left": "99",
  "data_found": "false"
}
```

> **Credits nahi katte** jab data na mile.

### Duplicate Request — Pehle Wala Abhi Chal Raha Hai

Agar user same number do baar jaldi tap kare:

```json
{
  "ok": "true",
  "type": "phone",
  "data": {
    "message": "Please wait, lookup already in progress"
  },
  "credits_left": "99",
  "data_found": "false"
}
```

> App mein lookup button **disable** karna best practice hai jab tak response na aaye.

### Errors

| Status | Message | Matlab |
|--------|---------|--------|
| `401` | Unauthorized | Token missing ya invalid |
| `402` | `Not enough credits` | Credits khatam — bonus ya purchase karein |
| `500` | Server error | External API fail — thodi der baad retry karein |

---

## 5. Credits System

### Lookup Cost

| Lookup Type | Endpoint | Cost (Credits) |
|-------------|----------|----------------|
| Phone | `POST /lookup/phone` | 1 |
| UPI | `POST /lookup/upi` | 1 |
| RC (Vehicle) | `POST /lookup/rc` | 2 |
| Aadhaar | `POST /lookup/aadhaar` | 3 |

### Credit Deduction Rules

1. **Sirf jab data mile** tab credit kata jata hai
2. **Data na mile** → credit safe, koi charge nahi
3. **Cached result** (pehle search hua number) par bhi credit lagta hai jab data ho
4. Naye account par **3 free credits** milte hain signup par

### Daily Bonus (Free Credits)

Har 24 ghante mein ek baar free credits claim kar sakte ho.

**Check karna:**
```
GET /credits/daily-bonus-status
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Claim karna:**
```
POST /credits/daily-bonus
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Success:**
```json
{
  "ok": "true",
  "message": "Daily bonus claimed successfully! +1 credit",
  "credits_left": "4",
  "bonus_claimed": "1"
}
```

### Credit Packs Dekhna (Login ki zaroorat nahi)

```
GET /offers/
```

---

## 6. Lookup History

Purani searches dekhne ke liye.

### List

```
GET /history/?limit=10&skip=0
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Single Item

```
GET /history/{history_id}
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Delete

```
DELETE /history/{history_id}
Authorization: Bearer YOUR_ACCESS_TOKEN
```

---

## 7. Authentication Details (Developers)

Har protected API call mein yeh header bhejein:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

| Detail | Value |
|--------|-------|
| Algorithm | HS256 (JWT) |
| Token Life | 24 hours |
| Refresh Token | **Nahi hai** — expire hone par dubara login karein |
| Password Storage | bcrypt hash (server side) |

### Response Format Note

Saari important values **string** mein aati hain:
- `"ok": "true"` (boolean nahi)
- `"data_found": "true"` ya `"false"`
- `"credits_left": "98"` (number nahi, string)

---

## 8. Complete Example (curl)

### Step 1 — Sign Up
```bash
curl -X POST "https://osint.examsaathi.site/auth/signup" \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"test@example.com\",\"password\":\"secret123\"}"
```

### Step 2 — Token Save Karo
Response se `access_token` copy karo.

### Step 3 — Profile Check
```bash
curl -X GET "https://osint.examsaathi.site/auth/me" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Step 4 — Phone Lookup
```bash
curl -X POST "https://osint.examsaathi.site/lookup/phone" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d "{\"query\":\"9876543210\"}"
```

### Step 5 — History Dekho
```bash
curl -X GET "https://osint.examsaathi.site/history/?limit=5&skip=0" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

## 9. App Integration Tips

### Recommended App Flow

```
App Start
   │
   ├─ Token saved hai? ──No──► Login / Sign Up Screen
   │         │
   │        Yes
   │         │
   ├─ GET /auth/me ──401──► Login Screen
   │         │
   │        200 OK
   │         │
   └─ Home Screen (Credits + Lookup)
              │
              ├─ POST /lookup/phone
              ├─ GET /history/
              └─ POST /credits/daily-bonus
```

### Best Practices

1. **Token storage** — plain text SharedPreferences mein mat rakho; encrypted storage use karo
2. **Lookup button** — request chal rahi ho to disable rakho (duplicate tap se bachne ke liye)
3. **402 error** — user ko credits khatam ka message dikhao + offers screen kholo
4. **401 error** — token expire; login screen par bhejo
5. **No data response** — user ko clearly batao "Koi record nahi mila" (credit safe hai)
6. **App startup** — `GET /config/` se version aur welcome message lo

### Public Config (No Auth)

```
GET /config/
GET /health
GET /offers/
```

---

## 10. FAQ

**Q: Kya web par signup kar sakte hain?**  
A: Abhi sirf API hai. Web par admin login hai (`/`) lekin woh admin panel ke liye hai, user signup ke liye nahi.

**Q: Password bhool gaya to?**  
A: Abhi password reset feature nahi hai. Admin se contact karein.

**Q: Token kitne din valid hai?**  
A: 24 ghante. Uske baad dubara login karna hoga.

**Q: Same number dobara search karne par credit lagega?**  
A: Haan, agar pehli baar data mila tha to har successful lookup par 1 credit lagega.

**Q: Data nahi mila to credit wapas?**  
A: Data nahi milne par credit kata hi nahi jata — koi wapasi ki zaroorat nahi.

**Q: Kitne digits ka number daalein?**  
A: 10-digit Indian mobile number (e.g. `9876543210`).

---

## Related Docs

| Document | Purpose |
|----------|---------|
| [API_REFERENCE.md](./API_REFERENCE.md) | Developer API quick reference |
| [ADMIN_PANEL.md](./ADMIN_PANEL.md) | Admin panel usage |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System design |

---

**Last Updated:** June 2026  
**API Version:** v1 (active routes: `/auth/*`, `/lookup/*`, `/history/*`, `/credits/*`)
