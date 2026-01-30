# ⚡ HITNI SETUP ZA VEČERAS - 30 MINUTA

## 🎯 CILJ: Radna aplikacija do sutra ujutru!

---

## ⏰ VREMENSKA LINIJA

- **0-10min:** Setup baze (Neon.tech - bez instalacije!)
- **10-15min:** Backend setup
- **15-20min:** Frontend setup
- **20-30min:** Test run

---

## 📋 ŠTA TI TREBA

1. ✅ Node.js (već imaš)
2. ✅ Email adresa (za Neon.tech i OpenAI)
3. ✅ 30 minuta vremena

**NE TREBA TI:**
- ❌ PostgreSQL instalacija (koristiš cloud)
- ❌ Kreditna kartica (sve besplatno)
- ❌ Docker, AWS, ili drugi komplikovani alati

---

## 🚀 KORAK 1: BAZA (10 minuta)

### 1.1 Registruj se na Neon.tech (Cloud PostgreSQL - BESPLATNO)

1. Idi na: **https://neon.tech**
2. Klikni "Sign Up" → Koristi Google/GitHub/Email
3. Potvrdi email (proveri inbox/spam)

### 1.2 Kreiraj bazu

1. Na Neon dashboard-u → "Create a project"
2. Project name: `most-do-stvarnosti`
3. Region: **Europe** (najbliža)
4. Klikni "Create Project"

### 1.3 Kopiraj Connection String

1. Videćeš "Connection Details"
2. Kopiraj **ceo** string koji počinje sa:
   ```
   postgresql://user:password@ep-xyz.eu-central-1.aws.neon.tech/...
   ```
3. Sačuvaj ga negde (Notepad) - trebaće ti za .env

### 1.4 Pokreni SQL Schema

1. U Neon dashboard-u → klikni "SQL Editor" (levo)
2. Otvori `database/schema.sql` iz projekta
3. **KOPIRAJ SVE** (Ctrl+A, Ctrl+C)
4. **ZALEPI** u SQL Editor
5. Klikni "Run" (ili Ctrl+Enter)
6. Trebalo bi da vidiš: "Successfully executed" ✅

**✅ GOTOVO! Baza je spremna.**

---

## 🔑 KORAK 2: OpenAI API (5 minuta)

### 2.1 Registruj se

1. Idi na: **https://platform.openai.com/signup**
2. Registruj se sa email-om
3. Potvrdi email

### 2.2 Dobij $5 free kredit

1. Možda će te pitati za broj telefona (verifikacija)
2. Dodaćeš $5 kredit automatically (besplatno)

### 2.3 Kreiraj API Key

1. Idi na: **https://platform.openai.com/api-keys**
2. Klikni "Create new secret key"
3. Name: `most-do-stvarnosti`
4. Klikni "Create"
5. **KOPIRAJ KEY** (počinje sa `sk-proj-...`)
6. Sačuvaj ga - **NIKAD VIŠE NEĆEŠ GA VIDETI!**

**✅ GOTOVO! Imaš AI pristup.**

---

## 💻 KORAK 3: BACKEND (5 minuta)

### 3.1 Terminal 1 - Backend setup

```bash
# Navigiraj u backend folder
cd backend

# Instaliraj sve pakete (može potrajati 2-3min)
npm install

# Kreiraj .env fajl
# Windows:
copy .env.example .env

# Mac/Linux:
cp .env.example .env
```

### 3.2 Uredi .env fajl

Otvori `backend/.env` i zameni:

```bash
# Zalepi svoj DATABASE_URL iz Neon.tech (korak 1.3)
DATABASE_URL="postgresql://user:pass@ep-xyz.eu-central-1.aws.neon.tech/most_do_stvarnosti"

# Ostavi ovako (već je dobro)
JWT_SECRET="super-tajni-kljuc-za-jwt-token-2026-raf-challenge"

# Zalepi svoj OpenAI key (korak 2.3)
OPENAI_API_KEY="sk-proj-tvoj-key-ovde..."

# Ostalo ostavi isto
PORT=5000
NODE_ENV=development
FRONTEND_URL="http://localhost:3000"
```

**SAČUVAJ FAJL!**

### 3.3 Pokreni backend

```bash
npm run dev
```

**Trebalo bi da vidiš:**
```
╔════════════════════════════════════════╗
║   🌉 MOST DO STVARNOSTI API           ║
║                                        ║
║   Server running on port 5000         ║
║   Environment: development            ║
╚════════════════════════════════════════╝
```

**✅ Backend radi! Ostavi terminal otvoren.**

---

## 🎨 KORAK 4: FRONTEND (5 minuta)

### 4.1 Terminal 2 - Novi terminal (ostavi prvi)

```bash
# Navigiraj u frontend folder
cd frontend

# Instaliraj pakete
npm install

# Pokreni frontend
npm run dev
```

**Trebalo bi da vidiš:**
```
VITE v5.x.x ready in 500 ms

➜  Local:   http://localhost:3000/
➜  Network: use --host to expose
```

**✅ Frontend radi!**

---

## 🧪 KORAK 5: TEST (5 minuta)

### 5.1 Otvori browser

Idi na: **http://localhost:3000**

### 5.2 Test Flow

1. **Login stranica** → Klikni "Registracija"
   - Email: `ana@test.com`
   - Password: `ana123`
   - Godine: `20`
   - Status: `Student`
   - Lokacija: `Srednji grad`
   - Klikni "Registruj se"

2. **Onboarding - Korak 1:** Klikni "Započni upitnik"

3. **Onboarding - Korak 2:** Trauma
   ```
   U srednjoj školi su me ismejavali kada sam odgovarao na času.
   Od tada izbegavam da pričam pred ljudima.
   ```
   Klikni "Nastavi"

4. **Onboarding - Korak 3:** Uverenja
   ```
   Uverenje 1: Ljudi će me osuđivati
   Uverenje 2: Nisam dovoljno dobar
   Uverenje 3: Svi će primetiti moju nervozu
   ```
   Klikni "Nastavi"

5. **Onboarding - Korak 4:** Ponašanja
   ```
   Ponašanje 1: Izbegavam kontakt očima
   Ponašanje 2: Govorim veoma tiho
   Ponašanje 3: Sedim pozadi u učionici
   ```
   Klikni "Nastavi"

6. **Onboarding - Korak 5:** Scenariji
   - Pomeri slider-e (npr. Učionica = 9, Hodnik = 6, itd.)
   - Klikni "Završi i generiši izazove 🚀"

7. **PAUZA** (10-15 sekundi)
   - Vidiš loading sa "AI generiše izazove..."
   - **OVO JE MAGIJA - OpenAI radi!** 🤖

8. **Dashboard**
   - Vidiš 3 izazova!
   - Klikni "Započni" na prvom (EASY)

9. **Pre-Challenge forma:**
   ```
   Šta mislite: Profesor će me ignorisati i drugi studenti će se smejati
   Sigurnost: 80%
   Posledice: Izgubićiu samopouzdanje potpuno
   ```
   Klikni "Započni izazov"

10. **Nazad na Dashboard**
    - Vidiš da je izazov "U toku"
    - Klikni "Završi"

11. **Post-Challenge forma:**
    ```
    Šta se desilo: Professor mi je odgovorio normalno, niko nije primetio nervozu
    Stvarna anksioznost: 20%
    Refleksija: Moja predviđanja su bila mnogo gora od stvarnosti
    ```
    Klikni "Završi izazov"

12. **DEKATASTROFIZACIJA EKRAN! 🎉**
    - Vidiš poređenje: 80% → 20% = 75% smanjenje!

13. **Timeline**
    - Klikni "Nazad na Dashboard"
    - Klikni "Timeline"
    - Vidiš grafikon sa prvim izazovom!

**✅ SVE RADI!!!**

---

## 🎬 DEMO ZA PROFESORA

### Pripremi Scenario:

1. **Pre demo:** Imaj test nalog već kreiran
2. **Pokažeš:**
   - Login (profesionalan UI)
   - Onboarding (5 koraka sa slider-ima)
   - AI generisanje (loading ekran)
   - Dashboard (3 izazova sa tajmerom)
   - Start Challenge (pre-challenge forma)
   - Complete Challenge (dekatastrofizacija sa vizualima)
   - Timeline (grafikon progresa)

### Ključne Tačke:

> "Profesor, ovo je CBT aplikacija koja koristi GPT-4 AI da generiše 
> **personalizovane** izazove na osnovu SPIN upitnika korisnika.
>
> Fokus je na **dekatastrofizaciji** - pokazujemo korisnicima da su njihova
> negativna predviđanja mnogo gora od stvarnosti.
>
> Sve je merljivo i vizualizovano kroz Timeline."

---

## 🆘 AKO NEŠTO NE RADI

### Problem: "Cannot connect to database"
**Rešenje:**
1. Proveri `DATABASE_URL` u `backend/.env`
2. URL mora biti ceo, sa `postgresql://` na početku
3. Proveri da li si pokrenuo schema.sql u Neon SQL Editor-u

### Problem: "OpenAI API error"
**Rešenje:**
1. Proveri `OPENAI_API_KEY` u `backend/.env`
2. Proveri da počinje sa `sk-proj-...`
3. Proveri usage na: https://platform.openai.com/usage
4. Ako nemaš kredit → dodaj payment method (može samo $1)

### Problem: "Port 5000 in use"
**Rešenje:**
```bash
# Promeni port u backend/.env
PORT=5001

# I u frontend/src/utils/api.ts:
const API_URL = 'http://localhost:5001/api';
```

### Problem: "npm install" ne radi
**Rešenje:**
```bash
# Obriši node_modules i package-lock.json
rm -rf node_modules package-lock.json

# Ponovo
npm install
```

---

## 📸 SCREENSHOT CHECKLIST

### Za prezentaciju, napravi screenshot-ove:

1. ✅ Login ekran (moderan dizajn)
2. ✅ Onboarding korak 5 (slider-i za scenarije)
3. ✅ Dashboard sa 3 izazova
4. ✅ Dekatastrofizacija ekran (80% → 20%)
5. ✅ Timeline grafikon

---

## 🏆 FINALE

**Nakon ovog setup-a imaš:**

1. ✅ Radnu aplikaciju (end-to-end)
2. ✅ AI personalizaciju (GPT-4)
3. ✅ Dekatastrofizaciju (auto poređenje)
4. ✅ Timeline tracking
5. ✅ Profesionalni UI

**Sve ovo za 0 dinara i 30 minuta! 🎉**

---

## 💡 BONUS - Kako da impresioniraš profesora:

**Reci ovo:**

> "Aplikacija koristi **naprednu AI tehnologiju** da analizira korisničke odgovore 
> i kreira **jedinstvene bihejvioralne eksperimente** specifične za njihovu situaciju.
> 
> Fokus na **dekatastrofizaciji** je klinički dokazan pristup iz CBT terapije.
> 
> Sve je **merljivo**, **vizualizovano** i **društveno korisno**.
> 
> Ovo nije samo app - ovo je **digitalni terapeutski asistent**."

**BOOM! 🎤💥**

---

**Srećno! Ti ovo možeš! 💪🚀**
