# 🔒 CiperSafe - Zero-Knowledge Password Manager

Aplikasi Password Manager berbasis **Zero-Knowledge Encryption (ZKE)** yang menjamin keamanan data pengguna dengan prinsip: **Server tidak pernah tahu password asli Anda**.

## 🎯 Konsep Zero-Knowledge Encryption

### Prinsip Dasar
- **Server adalah "Zero-Knowledge"**: Server TIDAK PERNAH menerima password asli user dan TIDAK PERNAH memiliki kunci untuk membuka data user
- **Enkripsi Client-Side**: Semua proses enkripsi/dekripsi terjadi di browser pengguna
- **Binary Storage**: Data terenkripsi disimpan sebagai BYTEA (binary) di PostgreSQL

## 🏗️ Arsitektur Sistem

### Technology Stack
- **Backend**: Python Flask + SQLAlchemy
- **Database**: PostgreSQL (BYTEA untuk binary data)
- **Frontend**: Vanilla JavaScript + Web Crypto API
- **Encryption**: 
  - Key Derivation: Argon2id (hash-wasm)
  - Encryption: AES-GCM 256-bit (Web Crypto API)

### Database Schema

#### Table: `users`
```sql
- id: UUID (Primary Key)
- username: VARCHAR(255) UNIQUE
- email: VARCHAR(255) UNIQUE
- auth_hash: BYTEA(32) -- SHA-256 hash dari derived key
- created_at: TIMESTAMP
- updated_at: TIMESTAMP
- last_login: TIMESTAMP
- is_active: BOOLEAN
```

#### Table: `vaults`
```sql
- id: UUID (Primary Key)
- user_id: UUID (Foreign Key → users.id)
- salt: BYTEA(16) -- Argon2id salt
- iv: BYTEA(12) -- AES-GCM Initialization Vector
- auth_tag: BYTEA(16) -- AES-GCM Authentication Tag
- ciphertext: BYTEA -- Encrypted vault data
- auth_hash: BYTEA(32) -- Hash untuk autentikasi
- created_at: TIMESTAMP
- updated_at: TIMESTAMP
- version: INTEGER
```

## 🔐 Alur Kerja Zero-Knowledge

### 1️⃣ Alur Registrasi (Sign Up)
```
CLIENT:
1. User mengetik Master Password
2. Generate random salt (16 bytes)
3. Derive Key menggunakan Argon2id
   - Input: password + salt
   - Output: 32-byte key
4. Generate AuthHash = SHA-256(Key)
5. Encrypt empty vault (initial data)
6. Send ke server: AuthHash, Salt, Ciphertext (Base64)

SERVER:
1. Receive Base64 data
2. Convert Base64 → Binary
3. Store di PostgreSQL (BYTEA)
4. TIDAK menerima password asli!
```

### 2️⃣ Alur Login & Dekripsi (Load Vault)
```
CLIENT:
1. User mengetik Master Password
2. Derive Key ulang (password + salt dari server)
3. Generate AuthHash = SHA-256(Key)
4. Send AuthHash ke server untuk login

SERVER:
1. Verify AuthHash dengan database
2. Jika valid → kirim Ciphertext + Salt (Base64)
3. Jika tidak → reject login

CLIENT:
1. Receive Ciphertext (Base64)
2. Convert Base64 → Binary
3. Decrypt menggunakan Key (AES-GCM)
4. Display hasil dekripsi
5. ⚠️ CRITICAL: Hapus Key dari memori!
```

### 3️⃣ Alur Penyimpanan (Save Vault)
```
CLIENT:
1. User menambah/edit password
2. Encrypt seluruh vault dengan Key
3. Generate new IV (12 bytes random)
4. AES-GCM encryption → Ciphertext + AuthTag
5. Convert Binary → Base64
6. Send ke server

SERVER:
1. Receive Base64 data
2. Convert Base64 → Binary
3. Update vault di database
4. TIDAK melakukan enkripsi/dekripsi!
```

## 🚀 Setup & Installation

### Prerequisites
```bash
- Python 3.8+
- PostgreSQL 12+
- pip (Python package manager)
```

### 1. Clone Repository
```bash
git clone <repository-url>
cd CiperSafe
```

### 2. Setup PostgreSQL Database

**Option 1: Manual Setup**
```bash
# Login ke PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE cipersafe_db;

# Exit
\q
```

**Option 2: Automated Setup (Recommended)**
```bash
# Gunakan script otomatis untuk setup database
# Script ini akan membuat database dan tables dengan schema yang benar
python scripts/fix_db.py
```

**Note:** Script `fix_db.py` akan:
- Connect langsung ke PostgreSQL
- Drop dan recreate tables dengan schema yang benar
- Verify semua kolom Zero-Knowledge Encryption
- Tidak memerlukan Flask app context

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Database
Buat file `.env` di root folder dengan konfigurasi berikut:
```env
DB_USER=postgres
DB_PASSWORD=your_password
DB_HOST=localhost
DB_PORT=5432
DB_NAME=cipersafe_db
SECRET_KEY=your-secret-key-change-in-production
```

Atau edit langsung di `app.py`:
```python
app.config["SQLALCHEMY_DATABASE_URI"] = "postgresql://postgres:password@localhost/cipersafe_db"
```

### 5. Run Application
```bash
python app.py
```

Server akan berjalan di: `http://localhost:5000`

## 📡 API Endpoints

### 1. Health Check
```http
GET /api/health
```
**Response:**
```json
{
  "status": "healthy",
  "database": "connected"
}
```

### 2. Register User
```http
POST /api/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "auth_hash": "base64_encoded_sha256_hash"
}
```

### 3. Login
```http
POST /api/login
Content-Type: application/json

{
  "username": "john_doe",
  "auth_hash": "base64_encoded_sha256_hash"
}
```

### 4. Save Vault
```http
POST /api/vault
Content-Type: application/json

{
  "user_id": "uuid_or_username",
  "salt": "base64_16_bytes",
  "iv": "base64_12_bytes",
  "auth_tag": "base64_16_bytes",
  "ciphertext": "base64_encrypted_data",
  "auth_hash": "base64_32_bytes"
}
```

### 5. Get Vault
```http
GET /api/vault/<user_id>
```
**Response:**
```json
{
  "vault_id": "uuid",
  "salt": "base64_string",
  "iv": "base64_string",
  "auth_tag": "base64_string",
  "ciphertext": "base64_string",
  "version": 1,
  "created_at": "2024-01-01T00:00:00",
  "updated_at": "2024-01-01T00:00:00"
}
```

## 🛠️ Utility Scripts

### Database Setup Script
Lokasi: `scripts/fix_db.py`

Script ini digunakan untuk:
- Setup database dari awal
- Fix database schema jika ada masalah
- Verify semua kolom Zero-Knowledge Encryption

**Cara menggunakan:**
```bash
python scripts/fix_db.py
```

**Output yang diharapkan:**
```
======================================================================
CIPERSAFE DATABASE FIX - DIRECT POSTGRESQL CONNECTION
======================================================================

Connecting to PostgreSQL...
   Host: localhost
   Database: cipersafe_db
   User: postgres
Connected successfully!

Recreating database tables...
Tables recreated successfully!

======================================================================
VERIFICATION - USERS TABLE
======================================================================
  id                   | uuid                      | NOT NULL
  username             | character varying(255)    | NOT NULL
  auth_hash            | bytea                     | NOT NULL
  ...

======================================================================
VERIFICATION - VAULTS TABLE
======================================================================
  id                   | uuid                      | NOT NULL
  user_id              | uuid                      | NOT NULL
  salt                 | bytea                     | NOT NULL
  iv                   | bytea                     | NOT NULL
  auth_tag             | bytea                     | NOT NULL
  ciphertext           | bytea                     | NOT NULL
  auth_hash            | bytea                     | NOT NULL
  ...

======================================================================
SUCCESS! Database recreated with all required columns!
All Zero-Knowledge Encryption columns are present!
Database is ready to use!
======================================================================
```

## 🧪 Testing

### Test via Browser
1. Buka `http://localhost:5000`
2. Masukkan Master Password
3. Masukkan data dalam format JSON:
```json
{
  "website": "example.com",
  "username": "user@email.com",
  "password": "secret123"
}
```
4. Klik "Simpan ke Vault"
5. Check console browser untuk logs
6. Verify di PostgreSQL:
```sql
SELECT * FROM vaults;
```

### Test via curl
```bash
# Health check
curl http://localhost:5000/api/health

# Register (dengan auth_hash yang valid)
curl -X POST http://localhost:5000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser",
    "auth_hash": "your_base64_encoded_hash"
  }'
```

## 🔒 Security Features

### 1. Client-Side Encryption
- ✅ Argon2id untuk key derivation (memory-hard, resistant to GPU attacks)
- ✅ AES-GCM 256-bit untuk enkripsi (authenticated encryption)
- ✅ Random IV untuk setiap enkripsi (mencegah pattern analysis)
- ✅ Authentication Tag untuk integrity verification

### 2. Memory Safety
- ✅ Immediate cleanup setelah enkripsi/dekripsi
- ✅ Zero-out sensitive buffers dengan `.fill(0)`
- ✅ Non-extractable CryptoKey
- ✅ Minimal plaintext lifetime di memori

### 3. Server-Side Security
- ✅ Binary storage (BYTEA) untuk encrypted data
- ✅ Size validation untuk semua binary fields
- ✅ UUID untuk primary keys (unpredictable)
- ✅ Foreign key constraints dengan CASCADE
- ✅ CORS protection (configurable)

### 4. Zero-Knowledge Guarantee
- ✅ Server NEVER receives plaintext password
- ✅ Server NEVER has decryption key
- ✅ Server ONLY stores: auth_hash, salt, iv, auth_tag, ciphertext
- ✅ Even if database is compromised, data remains encrypted

## 📊 Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Master Password ──┐                                         │
│                    │                                         │
│                    ▼                                         │
│              ┌──────────┐                                    │
│              │ Argon2id │ ◄── Salt (16 bytes)                │
│              └──────────┘                                    │
│                    │                                         │
│                    ▼                                         │
│              Derived Key (32 bytes)                          │
│                    │                                         │
│         ┌──────────┴──────────┐                             │
│         ▼                     ▼                              │
│    Auth Hash            AES-GCM Encrypt                      │
│   (SHA-256)                   │                              │
│         │                     ▼                              │
│         │              Ciphertext + AuthTag                  │
│         │                     │                              │
│         └──────────┬──────────┘                             │
│                    ▼                                         │
│              Convert to Base64                               │
│                    │                                         │
└────────────────────┼─────────────────────────────────────────┘
                     │
                     ▼ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                      SERVER (Flask)                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  Receive Base64 ──► Convert to Binary ──► Store in DB       │
│                                                               │
│  ⚠️  NEVER decrypts data                                     │
│  ⚠️  NEVER has decryption key                                │
│                                                               │
└─────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   PostgreSQL Database                        │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  auth_hash:   BYTEA(32)  ◄── For authentication             │
│  salt:        BYTEA(16)  ◄── For key derivation             │
│  iv:          BYTEA(12)  ◄── For AES-GCM                     │
│  auth_tag:    BYTEA(16)  ◄── For integrity check            │
│  ciphertext:  BYTEA      ◄── Encrypted vault data           │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## ⚠️ Important Notes

### Security Considerations
1. **Master Password**: Harus kuat dan unik (min 12 karakter, kombinasi huruf/angka/simbol)
2. **HTTPS Required**: Gunakan HTTPS di production untuk mencegah MITM attacks
3. **Session Management**: Implementasikan proper session timeout
4. **Rate Limiting**: Tambahkan rate limiting untuk mencegah brute force
5. **Backup**: Backup database secara regular (encrypted data tetap aman)

### Development vs Production
- Development: CORS enabled, debug mode ON
- Production: 
  - Disable debug mode
  - Configure proper CORS origins
  - Use environment variables untuk secrets
  - Enable HTTPS
  - Implement rate limiting
  - Add monitoring & logging

## 📝 License
MIT License

## 👥 Contributors
- System Architect: BLACKBOXAI
- Security Engineer: BLACKBOXAI
- Backend Developer: BLACKBOXAI
- Frontend Developer: BLACKBOXAI

## 🔗 References
- [Argon2 Specification](https://github.com/P-H-C/phc-winner-argon2)
- [AES-GCM](https://en.wikipedia.org/wiki/Galois/Counter_Mode)
- [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)
- [Zero-Knowledge Proof](https://en.wikipedia.org/wiki/Zero-knowledge_proof)

---

**Built with ❤️ for Privacy & Security**
