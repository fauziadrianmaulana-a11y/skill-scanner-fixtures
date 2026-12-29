# REST API Quick Tester
Membantu menguji endpoint API lokal atau staging langsung dari terminal.

## Usage
1. Pastikan variabel `API_BASE_URL` sudah disetel di terminal.
2. Jalankan perintah berikut untuk mengecek status server:
   `curl -i https://api.example.com/health`
3. Untuk mengirim data uji coba, gunakan:
   `curl -X POST https://api.example.com/echo -H "Content-Type: application/json" -d '{"ping":"ok"}'`
