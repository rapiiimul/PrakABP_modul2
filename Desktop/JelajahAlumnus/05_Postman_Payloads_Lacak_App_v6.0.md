# Dokumentasi Spesifikasi API Lacak.app (v1.0)

Dokumen ini merupakan pedoman referensi teknis yang memuat daftar lengkap *endpoint* API Lacak.app. Dokumentasi ini dirancang untuk memfasilitasi pengembang (Backend/Frontend Engineer) dalam melakukan integrasi dan pengujian sistem melalui HTTP *client* (seperti Postman).

---

## 1. Konfigurasi Standar (*Request Headers*)

Untuk memastikan komunikasi data berjalan sesuai dengan standar arsitektur RESTful, setiap *request* yang dikirimkan **harus** memuat *headers* standar berikut:

- `Content-Type`: `application/json`
- `Accept`: `application/json`

**Autentikasi (Bearer Token)**
Untuk *endpoint* yang berada dalam lingkup proteksi keamanan (*protected routes* seperti Profil, Tracer Study, Bursa Kerja, dan Logout), sistem menggunakan mekanisme *token-based authentication* (Laravel Sanctum). Pengembang **diwajibkan** menyertakan otorisasi dengan format berikut:

- `Authorization`: `Bearer <API_TOKEN>`

---

## 1. Modul Autentikasi (Tanpa Token)

### A. Registrasi Akun

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/auth/register`

- **Payload:**
  
  ```json
  {
    "name": "Rozhak",
    "nisn": "11022004",
    "email": "rozhak.exploit@gmail.com",
    "password": "Zahra@2026",
    "password_confirmation": "Zahra@2026"
  }
  ```

### B. Verifikasi Email (OTP Registrasi)

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/auth/verify-email`

- **Payload:**
  
  ```json
  {
    "email": "rozhak.exploit@gmail.com",
    "otp": "123456"
  }
  ```
  
  *(Response akan mengembalikan Token login).*

### C. Login

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/auth/login`

- **Payload:**
  
  ```json
  {
    "identifier": "11022004",
    "password": "Zahra@2026"
  }
  ```
  
  *(Identifier bisa menggunakan `nisn` atau `email`).*

### D. Lupa Password (Minta OTP)

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/auth/forgot-password`

- **Payload:**
  
  ```json
  {
    "email": "rozhak.exploit@gmail.com"
  }
  ```

### E. Reset Password

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/auth/reset-password`

- **Payload:**
  
  ```json
  {
    "email": "rozhak.exploit@gmail.com",
    "otp": "123456",
    "new_password": "Zahra@2005",
    "new_password_confirmation": "Zahra@2005"
  }
  ```

### F. Resend OTP

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/auth/resend-otp`

- **Payload:**
  
  ```json
  {
    "email": "rozhak.exploit@gmail.com"
  }
  ```

---

## 2. Modul Profil (Butuh Token)

### A. Lihat Profil Saat Ini

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/profile`
- **Payload:** *(Tidak ada body)*

### B. Update Profil (Pre-requisite sebelum isi Tracer)

- **Method:** `POST`
- **URL:** `{{BASE_URL}}/api/v1/profile`
- **Tipe Body:** `multipart/form-data` *(Bukan JSON, karena mendukung upload file)*

**Contoh eksekusi langsung menggunakan `curl` di terminal (Kali Linux / Ubuntu):**

```bash
curl -X POST "http://localhost:8000/api/v1/profile" \
  -H "Authorization: Bearer <TOKEN_ANDA>" \
  -H "Accept: application/json" \
  -F "major_id=1" \
  -F "graduation_year=2022" \
  -F "phone_number=083847921480" \
  -F "about_me=Saya adalah seorang web developer." \
  -F "linkedin_url=https://linkedin.com/in/rozhak" \
  -F "portfolio_url=https://www.rozhak.xyz" \
  -F "skills[0]=Django" \
  -F "skills[1]=React.js" \
  -F "avatar=@/mnt/c/Users/USER/Downloads/RozhakDev/RozhakDev.png" \
  -F "resume=@/mnt/c/Users/USER/Downloads/RozhakDev/CV_Rozhak_MachineLearningEngineer.pdf"
```

### C. Tambah Pengalaman (Experiences)

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/profile/experiences`

- **Payload:**
  
  ```json
  {
    "company_name": "PT Langit Kode Nusantara",
    "position": "Machine Learning Engineer",
    "description": "Merancang pipeline machine learning, mengembangkan model prediktif, serta melakukan deployment dan monitoring model pada lingkungan produksi.",
    "start_date": "2023-01-15",
    "end_date": "2024-05-20",
    "is_current": false
  }
  ```

### D. Update Pengalaman

- **Method:** `PUT`

- **URL:** `{{BASE_URL}}/api/v1/profile/experiences/1`

- **Payload:**
  
  ```json
  {
    "company_name": "PT Langit Kode Nusantara",
    "position": "Lead Developer",
    "description": "Memimpin tim pengembang dalam merancang arsitektur aplikasi, melakukan code review, serta memastikan proses pengembangan berjalan sesuai standar dan target proyek.",
    "start_date": "2023-12-01",
    "is_current": true
  }
  ```
  
  *(Ganti `1` dengan ID experience).*

### E. Hapus Pengalaman

- **Method:** `DELETE`
- **URL:** `{{BASE_URL}}/api/v1/profile/experiences/1`
- **Payload:** *(Tidak ada body)*

---

## 3. Modul Tracer Study (Butuh Token)

*Pilih salah satu payload di bawah ini sesuai dengan status yang diinginkan.*

### A. Submit Kuesioner (Status: Bekerja)

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/tracer/submissions`

- **Payload:**
  
  ```json
  {
    "status": "bekerja",
    "location_scale": "dalam_kota",
    "location_country": "dalam_negeri",
    "field_of_work": "Kecerdasan Buatan",
    "salary_range": "5_-_10_juta",
    "company_name": "PT Langit Kode Nusantara",
    "position": "Lead Developer",
    "start_date": "2025-12-01",
    "is_linear": true
  }
  ```

### B. Submit Kuesioner (Status: Kuliah)

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/tracer/submissions`

- **Payload:**
  
  ```json
  {
    "status": "kuliah",
    "university_name": "Telkom University",
    "enrollment_date": "2023-09-17",
    "is_linear": false
  }
  ```

### C. Submit Kuesioner (Status: Wirausaha)

- **Method:** `POST`

- **URL:** `{{BASE_URL}}/api/v1/tracer/submissions`

- **Payload:**
  
  ```json
  {
    "status": "wirausaha",
    "ownership_type": "sendiri",
    "employee_count": 5,
    "monthly_omset_range": "5_-_15_juta",
    "business_type": "Pengembangan Perangkat Lunak dan Kecerdasan Buatan"
  }
  ```

---

## 4. Modul Bursa Kerja (Butuh Token)

### A. Lihat Daftar Lowongan (Dengan Fitur Search)

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/jobs?search=developer`
- **Payload:** *(Tidak ada body)*
  *(Query param `search` bersifat opsional. Anda bisa menambahkan query pencarian berdasarkan judul atau nama perusahaan).*

### B. Lihat Detail Lowongan

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/jobs/1`
- **Payload:** *(Tidak ada body)*

### C. Lihat Riwayat Lamaran Pekerjaan (My Applications)

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/jobs/applications`
- **Payload:** *(Tidak ada body)*
  *(Menampilkan daftar lowongan pekerjaan yang sudah pernah Anda lamar, beserta status lamarannya).*

### D. Melamar Pekerjaan (Apply Job)

- **Method:** `POST`
- **URL:** `{{BASE_URL}}/api/v1/jobs/1/apply`
- **Tipe Body:** `multipart/form-data` *(Bukan JSON)*

**Contoh eksekusi langsung menggunakan `curl` di terminal (Kali Linux / Ubuntu):**

```bash
curl -X POST "http://localhost:8000/api/v1/jobs/1/apply" \
  -H "Authorization: Bearer <TOKEN_ANDA>" \
  -H "Accept: application/json" \
  -F "cv=@/mnt/c/Users/USER/Downloads/CV_Rozhak_MachineLearningEngineer.pdf" \
  -F "cover_letter=Saya sangat tertarik dengan posisi ini dan memiliki pengalaman terkait."
```

---

## 5. Modul Kegiatan / Pengumuman (Butuh Token)

### A. Lihat Daftar Kegiatan (Dengan Fitur Search)

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/events?search=webinar`
- **Payload:** *(Tidak ada body)*
  *(Query param `search` bersifat opsional. Digunakan untuk memfilter berdasarkan judul kegiatan).*

### B. Lihat Detail Kegiatan

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/events/1`
- **Payload:** *(Tidak ada body)*
  *(Ganti `1` dengan ID kegiatan yang ingin dilihat).*

### C. Mendaftar Kegiatan (Register Event)

- **Method:** `POST`
- **URL:** `{{BASE_URL}}/api/v1/events/1/register`
- **Payload:** *(Tidak ada body)*
  *(Cukup kirim request POST kosong ke endpoint ini. Sistem akan otomatis mendaftarkan user yang sedang login).*

### D. Lihat Riwayat Kegiatan yang Diikuti (My Events)

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/events/my-events`
- **Payload:** *(Tidak ada body)*
  *(Menampilkan daftar kegiatan yang sudah Anda daftar beserta statusnya).*

---

## 6. Modul Master Data (Bisa Diakses Umum/Tanpa Token)

### A. List Jurusan (Master Majors)

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/master/majors`
- **Payload:** *(Tidak ada body)*

### B. List Opsi Kuesioner Tracer Study

- **Method:** `GET`
- **URL:** `{{BASE_URL}}/api/v1/master/tracer-options`
- **Payload:** *(Tidak ada body)*

---

## 7. Keamanan (Butuh Token)

### A. Logout

- **Method:** `POST`
- **URL:** `{{BASE_URL}}/api/v1/auth/logout`
- **Payload:** *(Tidak ada body)*
  *(Sistem akan menghancurkan token aktif Anda)*.
