# 🌉 MOST DO STVARNOSTI - Setup Vodič

**CBT Aplikacija za Prevazilaženje Socijalne Anksioznosti**  
**RAF Challenge 2026**

---

## 🚀 BRZO POKRETANJE (Za večeras!)

### KORAK 1: Baza podataka (PostgreSQL)

#### Opcija A: Lokalno (za testiranje)
```bash
# Instaliraj PostgreSQL
# Windows: https://www.postgresql.org/download/windows/
# Mac: brew install postgresql

# Kreiraj bazu
createdb most_do_stvarnosti

# Pokreni schema
psql most_do_stvarnosti < database/schema.sql
```

#### Opcija B: BESPLATNO ONLINE (PREPORUČUJEM - bez instalacije!)
1. Idi na **https://neon.tech** (besplatno, bez kreditne kartice)
2. Registruj se sa email-om
3. Klikni "Create Project" → Ime: `most-do-stvarnosti`
4. Kopiraj Connection String (počinje sa `postgresql://`)
5. Idi na SQL Editor
6. Kopiraj **SVE** iz `database/schema.sql` i pokreni

---

### KORAK 2: OpenAI API (za AI generisanje)

#### Besplatna opcija ($5 kredit):
1. Idi na **https://platform.openai.com/signup**
2. Registruj se (dobijaš $5 besplatno za testiranje)
3. Idi na **https://platform.openai.com/api-keys**
4. Klikni "Create new secret key"
5. Kopiraj ključ (počinje sa `sk-...`)

> **Napomena:** $5 je dovoljno za ~50-100 generisanja izazova. Savršeno za demo!

---

### KORAK 3: Backend Setup

```bash
cd backend

# Instaliraj dependencies
npm install

# Kopiraj .env template
cp .env.example .env

# Otvori .env i upisi:
# - DATABASE_URL (iz Neon.tech ili lokalno)
# - OPENAI_API_KEY (iz OpenAI)
# Ostalo ostavi kao jes te
```

**Tvoj `.env` fajl treba da izgleda:**
```
DATABASE_URL="postgresql://user:pass@ep-xyz.neon.tech/most_do_stvarnosti"
JWT_SECRET="super-tajni-kljuc-za-jwt-token-2026-raf-challenge"
OPENAI_API_KEY="sk-proj-abc123..."
PORT=5000
NODE_ENV=development
FRONTEND_URL="http://localhost:3000"
```

**Pokreni backend:**
```bash
npm run dev
```

Trebalo bi da vidiš:
```
╔════════════════════════════════════════╗
║   🌉 MOST DO STVARNOSTI API           ║
║   Server running on port 5000         ║
╚════════════════════════════════════════╝
```

---

### KORAK 4: Frontend Setup

**Novi terminal:**
```bash
cd frontend

# Instaliraj dependencies
npm install

# Pokreni frontend
npm run dev
```

Trebalo bi da vidiš:
```
VITE ready in 500 ms
➜  Local:   http://localhost:3000/
```

---

## ✅ TESTIRANJE

### 1. Otvori browser: **http://localhost:3000**

### 2. Registruj se:
- Email: `test@test.com`
- Password: `test123`
- Popuni ostale podatke

### 3. Onboarding (5 koraka):
- Popuni trauma, uverenja, ponašanja
- Oceni scenarije (slider-i)
- Klikni "Završi i generiši izazove"
- **AI će generisati 3 personalizovana izazova!** 🤖

### 4. Dashboard:
- Vidiš 3 izazova (easy, medium, hard)
- Klikni "Započni" na prvom

### 5. Pre-Challenge forma:
- Napiši šta misliš da će se desiti
- Postavi % sigurnosti
- Klikni "Započni izazov"

### 6. (Izvršiš izazov u stvarnosti)

### 7. Vrati se i klikni "Završi":
- Upiši šta se stvarno desilo
- Vidiš DEKATASTROFIZACIJU! 🎉

### 8. Timeline:
- Vidiš grafikon progresa
- Poređenje predviđanja vs stvarnost

---

## 🎯 ŠTA POKAZATI PROFESORU SUTRA

### Demo Scenario:
```
1. Login ekran → Moderan dizajn ✅
2. Onboarding → 5 koraka sa slajderima ✅
3. AI generisanje → "Molim sačekajte, AI generiše izazove..." ✅
4. Dashboard → 3 personalizovana izazova sa tajmerom ✅
5. Start challenge → Pre-challenge predviđanja ✅
6. Complete challenge → Dekatastrofizacija sa vizualnim poređenjem ✅
7. Timeline → Grafikon sa % smanjenja anksioznosti ✅
```

### Ključne tačke:
- ✅ **Personalizacija:** AI kreira izazove NA OSNOVU odgovora
- ✅ **Dekatastrofizacija:** Automatsko poređenje predviđanje vs stvarnost
- ✅ **Progres tracking:** Timeline pokazuje napredak
- ✅ **Moderni dizajn:** Tailwind CSS, gradijenti, animacije

---

## 🐛 Česti Problemi

### "Cannot connect to database"
→ Proveri da li je `DATABASE_URL` tačan u `.env`

### "OpenAI API error"
→ Proveri da li imaš kredit na OpenAI nalogu (https://platform.openai.com/usage)

### "Port 5000 already in use"
→ Promeni `PORT=5001` u `.env`

### "Module not found"
→ `npm install` ponovo

---

## 📊 DATABASE STRUKTURA

```
users → cognitive_maps → challenges → challenge_timeline
                             ↓
                         (3 izazova u 7 dana ciklus)
```

---

## 🎨 CUSTOMIZACIJA

### Promeni broj izazova:
`backend/src/controllers/quizController.ts` → linija sa `Kreiraj 3 izazova`

### Promeni trajanje ciklusa:
`database/schema.sql` → `duration_days INTEGER DEFAULT 7`

### Promeni boje:
`frontend/src` stranice → Tailwind klase (`bg-indigo-600`, itd.)

---

## 📞 Pomoć

Ako nešto ne radi:
1. Proveri konzolu u browseru (F12)
2. Proveri terminal (backend log)
3. Proveri da li je baza kreirana (SQL query)

---

## 🏆 SREĆNO NA RAF CHALLENGE-U!

**Tvoja aplikacija ima:**
- ✅ AI personalizaciju (OpenAI GPT-4)
- ✅ Napredni CBT koncept (Dekatastrofizacija)
- ✅ Profesionalni dizajn
- ✅ Merljive rezultate
- ✅ Društvenu korisnost

**Ovo je WINNIG formula!** 🚀
