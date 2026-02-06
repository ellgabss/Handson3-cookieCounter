Eksperimen 1

sessionTest: [hilang/ada?] _ada__________
persistentTest: [hilang/ada?] _ada__________

Eksperimen 2

Halaman	                    cookieRoot	        cookieAdmin
/index.html	                     ✓ 	                ✗
/admin/index.html	             ✓ 	                ✓ 
/admin/dashboard/index.html	     ✓                  ✓ 

Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗? ✓ 
- /admin/dashboard ✓ atau ✗? ✓
- /profile ✓ atau ✗? ✗
- / ✓ atau ✗? ✗

Eksperimen 3

Cookie Secure tersimpan di localhost HTTP? _Ya____
Mengapa bisa tersimpan? Karena browser (seperti Chrome dan Firefox) memberikan pengecualian terhadap localhost dan menganggapnya sebagai "Secure Context". Hal ini dilakukan untuk memudahkan pengembang (developer) melakukan pengujian fitur keamanan tanpa harus memasang sertifikat SSL/HTTPS di komputer lokal.

Pertanyaan Refleksi

Jawab pertanyaan berikut di bagian "Catatan Eksperimen":

1. Mengapa session cookie (tanpa Max-Age) berguna untuk login?
2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.
3. Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?
4. Kapan sebaiknya menggunakan Expires vs Max-Age?
5. Apa yang terjadi jika Domain cookie di-set ke `.example.com`?

Jawab

1. Karena session cookie akan otomatis dihapus saat browser ditutup. Ini mencegah orang lain yang menggunakan komputer yang sama untuk masuk ke akun pengguna setelah browser ditutup.
2.  - HttpOnly: true: Mencegah pencurian session lewat XSS (JavaScript tidak bisa baca).
    - Secure: true: Memastikan session hanya dikirim lewat jalur terenkripsi (HTTPS).
    - SameSite: Lax/Strict: Mencegah serangan CSRF.
3. Jika aplikasi terkena serangan Cross-Site Scripting (XSS), hacker bisa mencuri session ID menggunakan perintah document.cookie dan melakukan session hijacking (mengambil alih akun korban).
4.  - Max-Age: Lebih modern dan presisi (dalam detik). Lebih disarankan.
    - Expires: Menggunakan tanggal absolut. Berguna jika Anda ingin cookie kadaluwarsa pada tanggal/jam spesifik       tertentu.
5. Cookie tersebut akan tersedia dan dikirim ke semua subdomain dari domain tersebut (misalnya app.example.com, blog.example.com, dll).