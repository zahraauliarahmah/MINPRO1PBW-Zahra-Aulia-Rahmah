# Pemograman Berbasis Web

Nama: Zahra Aulia Rahmah

NIM: 2409116020

Sistem Informasi Kelas A

<img width="2592" height="864" alt="Brown and White Bold Food Big Promo Billboard" src="https://github.com/user-attachments/assets/d060aed3-3bef-4cb2-8402-d32eb1ccf204" />

# Deskripsi Project 

Website ini merupakan project portfolio berbasis web yang dibuat menggunakan HTML, CSS, Bootstrap 5, dan Vue JS.  

Website ini bersifat statis dan dirancang untuk menampilkan informasi pribadi seperti profil, kemampuan (skills), project, serta sertifikat diri saya.

# Tujuan Pembuatan Website

- Menampilkan informasi profil secara terstruktur dan profesional
- Melatih pemahaman tentang struktur dasar HTML
- Menerapkan CSS untuk mempercantik tampilan website
- Menggunakan Bootstrap 5 untuk membantu proses layouting dan responsive design
- Menggunakan Vue JS untuk membuat tampilan lebih dinamis meskipun data tetap bersifat statis

# Tampilan Setiap Section/Fitur

1. Navbar
  berada di bagian atas halaman dan berfungsi sebagai navigasi utama untuk berpindah antar section.

Menu yang tersedia:
- Home
- About
- Projects
- Certificates

Navbar dapat ditekan dan langsung memunculkan section yang kita ingin lihat. 

<img width="1885" height="898" alt="image" src="https://github.com/user-attachments/assets/1dcafdf1-26df-41eb-b8b6-a7c2cc218ca9" />

2. Home
  Hero section merupakan bagian pertama yang dilihat ketika website dibuka.  
Bagian ini berisi:

- Judul besar “Portfolio”
- Tahun
- Foto profil berbentuk lingkaran dengan border gradient
- Nama lengkap
- Deskripsi singkat tentang diri
- Tombol navigasi ke section About

Layout menggunakan Bootstrap Grid System (`row`, `col-md-4`) sehingga konten tersusun rapi dan seimbang.  
Styling tambahan seperti background, shadow, dan efek hover dibuat menggunakan CSS.

3.  About Me
  Section About Me berisi informasi lebih detail mengenai diri saya, yaitu:

- Deskripsi singkat sebagai mahasiswi Sistem Informasi
- Skills dalam bentuk progress bar

Progress bar dibuat menggunakan komponen Bootstrap (`progress` dan `progress-bar`).  
Data skill ditampilkan menggunakan Vue JS dengan perulangan `v-for`, sehingga setiap skill ditampilkan secara dinamis berdasarkan data yang ada di dalam `data()`.

Contoh skill yang ditampilkan:
- HTML
- CSS
- JavaScript
- UI/UX

<img width="1885" height="895" alt="image" src="https://github.com/user-attachments/assets/e1f92193-8ced-4ad0-8f5e-c99eeb5fc2e8" />

4. Projects
  Section Projects menampilkan beberapa project yang pernah dibuat dalam bentuk card layout.

Setiap card berisi:
- Gambar project
- Judul project
- Deskripsi singkat

Layout menggunakan Bootstrap Grid System agar responsive.  
Data project disimpan dalam array di Vue JS dan ditampilkan menggunakan `v-for`.

<img width="1876" height="890" alt="image" src="https://github.com/user-attachments/assets/0f0fb2b2-c5f2-4393-a921-ef32da5b5890" />

5. Certificates

Section Certificates menampilkan daftar sertifikat yang pernah diperoleh.

Setiap card berisi:
- Gambar sertifikat
- Judul sertifikat
- Tahun perolehan

Layout menggunakan `col-md-3` sehingga membentuk grid yang rapi pada layar besar dan otomatis menyesuaikan pada layar kecil.

<img width="1875" height="890" alt="image" src="https://github.com/user-attachments/assets/92a5d4d3-cd83-447a-86ea-247782eb6c9f" />

6. Footer

Footer berada di bagian bawah halaman dan berisi informasi nama pembuat website.

# Penjelasan Code Setiap Section/Fitur

1. Struktur Dasar HTML

Website ini menggunakan struktur dasar HTML5 yang terdiri dari <!DOCTYPE html> sebagai penanda bahwa dokumen menggunakan standar HTML5, <html lang="en"> sebagai elemen utama pembungkus seluruh halaman, <head> yang berisi metadata, title, link Bootstrap, Google Font, serta file CSS, dan <body> sebagai tempat seluruh konten website ditampilkan. Di dalam <head> terdapat meta charset UTF-8, meta viewport agar website responsive di perangkat mobile, Bootstrap 5 CDN, Google Font Poppins, serta file CSS eksternal style.css. Seluruh isi website dibungkus dalam <div id="app"> karena digunakan sebagai root element untuk Vue JS.

2. Navbar

Navbar dibuat menggunakan Bootstrap dengan tambahan class custom glass-nav. Class navbar-expand-lg membuat navbar akan collapse pada layar kecil, sedangkan fixed-top membuat navbar tetap berada di atas saat halaman di-scroll. Elemen container digunakan agar isi navbar rapi dan berada di tengah. Fitur navbar-toggler dan collapse navbar-collapse digunakan untuk membuat menu dapat dibuka dan ditutup pada tampilan mobile. Class justify-content-end digunakan untuk meratakan menu ke sebelah kanan. Setiap menu menggunakan anchor seperti href="#home" yang mengarah ke section sesuai id-nya. Styling tambahan pada .glass-nav memberikan efek transparan dengan background rgba dan efek blur (glass effect).

3. Hero Section (Home)

Hero section memiliki id home dan menggunakan struktur Bootstrap Grid dengan row align-items-center, sehingga konten tersusun dalam tiga kolom sejajar secara vertikal. Kolom pertama menampilkan tahun 2026 dengan class year-text yang memiliki ukuran font besar, tebal, dan warna biru muda. Kolom kedua menampilkan foto profil dengan class zara yang diberi efek lingkaran menggunakan border-radius: 50%, border gradient, bayangan (box shadow), serta ukuran yang responsive. Kolom ketiga menampilkan nama menggunakan Vue interpolation {{ name }}, deskripsi singkat, dan tombol “Explore More” dengan class custom btn-baby yang memiliki warna biru, bentuk rounded, dan efek transisi saat hover. Selain itu, terdapat elemen dekoratif bertuliskan “PORTFOLIO” dengan class big-text yang diposisikan secara absolute dan berfungsi sebagai background text agar tampilan terlihat lebih editorial.

4. About Section

Section About memiliki id about dan menampilkan judul di tengah, kemudian dua kolom yang terdiri dari gambar dan teks. Kolom kiri menampilkan gambar dengan class img-fluid rounded-4 shadow dari Bootstrap sehingga gambar menjadi responsive, memiliki sudut membulat, dan bayangan. Kolom kanan berisi deskripsi singkat serta daftar skill yang ditampilkan menggunakan Vue dengan v-for="skill in skills". Setiap skill memiliki nama dan progress bar Bootstrap. Lebar progress bar diatur secara dinamis menggunakan binding :style="{width: skill.level + '%'}" sehingga menyesuaikan dengan nilai persentase yang ada di dalam data Vue.

5. Projects Section

Section Projects memiliki id projects dan menggunakan background gradient yang diatur melalui class .gradient-bg. Bagian ini menggunakan row g-4 untuk memberikan jarak antar kolom dan col-md-4 agar dalam satu baris terdapat tiga kolom pada layar ukuran medium ke atas. Data project ditampilkan menggunakan v-for="project in projects" dari Vue JS. Setiap project ditampilkan dalam bentuk card dengan class card project-card h-100, di mana h-100 berfungsi agar semua card memiliki tinggi yang sama. Card juga memiliki efek hover berupa pergeseran ke atas dan tambahan bayangan untuk memberikan kesan interaktif.

6. Certificates Section

Section Certificates memiliki id certificates dan menggunakan layout col-md-3 sehingga dalam satu baris terdapat empat kolom pada layar ukuran medium ke atas. Data sertifikat ditampilkan menggunakan v-for="cert in certificates" dari Vue JS. Setiap sertifikat ditampilkan dalam bentuk card dengan class cert-card, berisi gambar, judul, dan tahun. Card memiliki efek hover yang sama seperti pada project agar tampilan lebih konsisten dan interaktif.

7. Footer

Footer dibuat sederhana menggunakan <footer> dengan class text-center py-4 gradient-bg text-white. Class text-center digunakan untuk meratakan teks ke tengah, py-4 untuk memberikan padding atas dan bawah, gradient-bg untuk memberikan background gradasi warna, dan text-white untuk mengatur warna teks menjadi putih. Footer berfungsi sebagai penutup halaman yang menampilkan nama pembuat website.

8. Vue JS 3

Vue JS digunakan untuk menyimpan dan menampilkan data secara dinamis. Instance Vue dibuat menggunakan createApp() dan dihubungkan ke elemen dengan id app melalui .mount('#app'). Data disimpan di dalam data() yang berisi nama, skills, projects, dan certificates. Vue digunakan untuk menampilkan data dengan interpolation {{ }}, melakukan perulangan menggunakan v-for, serta binding atribut seperti :src untuk gambar dan :style untuk mengatur lebar progress bar. Walaupun menggunakan Vue, data yang digunakan tetap bersifat statis dan tidak terhubung dengan API atau database.

9. CSS Custom

File style.css digunakan untuk mengatur tampilan tambahan di luar Bootstrap. CSS mengatur penggunaan font Poppins, efek glass pada navbar, border gradient pada foto profil, background gradient pada beberapa section, efek hover pada card, serta animasi transisi. Selain itu, digunakan media query @media (max-width: 992px) untuk menyesuaikan ukuran teks dan elemen lain agar tetap nyaman dilihat pada layar yang lebih kecil.

# Teknologi yang digunakan

1. HTML5

HTML5 digunakan sebagai struktur dasar website. HTML menyusun elemen seperti navbar, section, gambar, teks, card, dan footer agar tertata rapi dan terstruktur.

2. CSS3

CSS3 digunakan untuk mengatur tampilan dan desain website, seperti penggunaan font Poppins, efek glass pada navbar, border gradient pada foto profil, background gradient, hover effect pada card, serta pengaturan responsive dengan media query.

3. Bootstrap 5

Bootstrap 5 membantu dalam proses layouting dan styling, seperti pembuatan navbar, grid system (container, row, col), card, button, progress bar, spacing, dan responsive breakpoints agar website otomatis menyesuaikan ukuran layar.

4. Vue JS 3

Vue JS 3 digunakan untuk menampilkan data secara dinamis menggunakan data(), v-for, interpolation {{ }}, serta binding seperti :src dan :style. Data yang digunakan tetap bersifat statis.

5. Google Fonts

Google Fonts digunakan untuk memberikan tampilan tipografi yang lebih modern dan konsisten menggunakan font Poppins.
