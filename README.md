Eksperimen 1: Session Cookie vs Persistent Cookie
sessionTest: hilang
persistentTest: ada

Eksperimen 2: Path Restriction
Halaman	                            cookieRoot	    cookieAdmin
/index.html                              ✓                ✗
/admin/index.html                        ✓                ✓
/admin/dashboard/index.html	             ✓                ✓

Eksperimen 3: Secure Flag
Cookie Secure tersimpan di localhost HTTP? Tidak
Mengapa bisa tersimpan? Karena browser memberikan pengecualian khusus untuk alamat 127.0.0.1
agar dapat menguji fitur keamanan tanpa memerlukan https yang asli.

Pertanyaan Refleksi

1. Mengapa session cookie (tanpa Max-Age) berguna untuk login?
Karena siafatnya sementara dan cookie bakal otomatis terhapus begitu user menutup browsernya.
2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.
Jadi Session ID itu kunci masuk ke akun user jadi HttpOnly wajib ada supaya gabisa di curi oleh skrip jahat.
Secure juga penting alasannya, supaya data cuma dikirim lewat jalur https.
3. Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?
Resiko yaitu session hijacking.
4. Kapan sebaiknya menggunakan Expires vs Max-Age?
Expires itu biasanya dipakai kalau kita mau tentuin tanggal mati spesifik.
Max-age itu biasanya dipakai kalau kita mau hitung mundur tapi yang pasti cookienya bakal hilang dalam satu jam.
5. Apa yang terjadi jika Domain cookie di-set ke `.example.com`?
Yang terjadi cookienya bakal berbagi ke sub-domain.