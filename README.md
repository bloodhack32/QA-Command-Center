# QA Command Center

Aplikasi web untuk mencatat dan memantau pekerjaan QA di satu tempat. Data yang diisi lewat form disimpan ke Google Sheet.

## Kegunaan

| Modul | Fungsi |
|---|---|
| **QA Summary** | Mencatat permintaan QA, status, environment, durasi pengerjaan, versi APK, dan rilis. |
| **Bug Report** | Mencatat bug beserta langkah reproduksi, severity, priority, PIC, status, dan tanggal selesai. |
| **Test Case** | Menyusun test case dan mencatat hasil eksekusinya (Passed, Failed, Blocked, dan lainnya). |

Manfaatnya:

- Progres QA terlihat tanpa harus merekap manual.
- Bug dan hasil pengujian terdokumentasi dengan format yang seragam.
- Tim bisa melihat data yang sama, dengan hak akses sesuai peran.

## Cara kerja

```mermaid
flowchart LR
    A[Frontend<br>GitHub Pages] --> B[Backend<br>Google Apps Script] --> C[(Google Sheet)]
```

## Hak akses

Login memakai email, password, dan kode OTP saat mendaftar atau lupa password.

| Peran | Hak |
|---|---|
| Admin | Melihat, menambah, mengubah, dan menghapus data |
| Review | Hanya melihat |

## Cara pasang

1. Siapkan Google Sheet dengan tab `Summary`, `Bug Report`, dan `Test Case`.
2. Salin `Code.gs` ke Google Apps Script.
3. Isi **Script Properties**: `SPREADSHEET_ID`, `ADMIN_EMAILS`, serta `REVIEWER_EMAILS` dan `GEMINI_API_KEY` bila perlu.
4. Deploy sebagai **Web App** dengan **Execute as: Me** dan akses **Anyone**.
5. Tempel URL `/exec` ke `config.js`.
6. Aktifkan **GitHub Pages**, lalu buka `login.html`.

## Keamanan

Jangan menyimpan password, API key, atau data internal di repositori publik.
