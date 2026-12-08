# Klasifikasi dan Tinjauan Software Matematika
NIM  : 25030630078


## 1. Tabel Perbandingan Kategori dan Pengalaman Software

Keterangan Kolom Kegunaan:
[1] CAS (Matematika Simbolik)
[2] Analisis Numerik
[3] Statistika
[4] Geometri
[5] Optimisasi
[6] Pendidikan (Pembelajaran) Matematika


=========================================================================================================================================
Kelompok        | Nama Software &amp; Website                        | [1] | [2] | [3] | [4] | [5] | [6] | Pengalaman Anda
=========================================================================================================================================
Komersial       | MATLAB (www.mathworks.com)                     |  v  | vvv |  v  |  v  |  v  |  v  | Menguasai
                | Maple (www.maplesoft.com)                      | vvv | vvv |  v  |  -  |  v  |  v  | Sudah tahu tetapi belum pernah menggunakan


---

Shareware       | Graphmatica (softpile.com/graphmatica)         |  -  |  v  |  -  |  -  |  -  | vv  | Baru tahu


---

Gratis          | GeoGebra (www.geogebra.org)                    |  v  |  -  |  v  | vvv |  -  | vvv | Menguasai


---

Open Source     | GNU Octave (www.gnu.org/software/octave)       |  v  | vvv |  v  | vv  | vv  | vv  | Menguasai
                | Euler Math Toolbox / EMT (euler.sourceforge.net)| -  | vvv |  v  |  -  |  v  | vvv | Menguasai
=========================================================================================================================================


## 2. Keterangan Singkat Masing-Masing Software

*** 1) MATLAB
MATLAB (singkatan dari "matrix laboratory") adalah aplikasi untuk komputasi numerik multi-paradigma dan bahasa pemrograman komersial yang dikembangkan oleh MathWorks. MATLAB memungkinkan manipulasi matriks, menggambar grafik fungsi dan data, implementasi algoritma, pembuatan antarmuka pengguna, dan antarmuka dengan program yang ditulis dalam bahasa lain. Meskipun ditujukan terutama untuk komputasi numerik, MATLAB menyediakan fasilitas untuk komputasi simbolik menggunakan MuPAD, serta paket tambahan Simulink untuk simulasi multi-domain grafis.


Contoh demonstrasi manipulasi matriks di EMT:


\>A = [1, 2, 3; 4, 5, 6; 7, 8, 10]


                1             2             3 
                4             5             6 
                7             8            10 

\>det(A), inv(A)


    -3
        -0.666667      -1.33333             1 
        -0.666667       3.66667            -2 
                1            -2             1 

*** 2) Maple
Maple adalah software komputasi matematika komersial yang dikembangkan oleh Maplesoft. Software ini sangat terkenal dengan kapabilitas sistem aljabar komputer (CAS) yang sangat kuat, penanganan kalkulus simbolik tingkat lanjut, serta alat visualisasi matematika yang interaktif. Maple banyak digunakan oleh matematikawan, ilmuwan, dan mahasiswa teknik untuk riset, penyelesaian persamaan analitik, serta pengembangan materi pembelajaran interaktif.


Contoh demonstrasi kalkulus simbolik (Maxima) di EMT:


\>&factor(x^4 - 1)


    
                                             2
                           (x - 1) (x + 1) (x  + 1)
    

\>&integrate(x^2 \* sin(x), x)


    
                                            2
                         2 x sin(x) + (2 - x ) cos(x)
    

*** 3) Graphmatica
Graphmatica merupakan aplikasi untuk menggambar grafik persamaan yang handal, mudah digunakan, dengan fitur numerik dan kalkulus. Software ini dapat memplot grafik fungsi Cartesian, relasi, pertidaksamaan, persamaan diferensial polar, parametrik, hingga biasa, serta membantu menemukan titik kritis, solusi persamaan, dan titik potong kurva secara numerik maupun grafis.


Contoh demonstrasi grafik fungsi dan pencarian akar numerik di EMT:


\>plot2d("x^3 - 3\*x + 1", -3, 3);

\>solve("x^3 - 3\*x + 1", 0)


    0.347296355334

*** 4) GeoGebra
GeoGebra adalah software matematika dinamis untuk semua jenjang pendidikan yang menyatukan geometri, aljabar, spreadsheet, grafik, statistik, dan kalkulus dalam satu paket yang mudah digunakan. GeoGebra dikembangkan dengan komunitas jutaan pengguna di seluruh dunia dan telah menjadi penyedia terkemuka perangkat lunak matematika dinamis untuk mendukung pendidikan STEM.


Contoh demonstrasi visualisasi 2D dan 3D di EMT:


\>plot2d("sin(x)", 0, 2\*pi, title="Grafik Fungsi Sinus");

\>plot3d("x^2 - y^2", title="Permukaan Pelana");


*** 5) GNU Octave
GNU Octave adalah bahasa tingkat tinggi yang terutama ditujukan untuk komputasi numerik. Software ini menyediakan antarmuka baris perintah untuk memecahkan masalah linear dan nonlinier secara numerik menggunakan bahasa yang sebagian besar kompatibel dengan MATLAB. GNU Octave didistribusikan secara bebas di bawah lisensi GNU GPL dan awalnya ditulis oleh John W. Eaton bersama para kontributor lainnya.


Contoh demonstrasi penyelesaian sistem persamaan linear Ax = b di EMT:


\>b = [1; 2; 3];

\>x = A \\ b


        -0.333333 
         0.666667 
                0 

*** 6) Euler Math Toolbox (EMT)
Euler Math Toolbox adalah software penjelajah matematika bebas dan open-source yang menggabungkan kemampuan numerik berkinerja tinggi (menggunakan kernel numerik sendiri atau Maxima untuk aljabar simbolik) ke dalam satu antarmuka terintegrasi. EMT dilengkapi dengan kemampuan grafik 2D dan 3D yang interaktif, dukungan penuh terhadap format penulisan LaTeX, serta sangat ideal digunakan untuk komputasi matematika, penyusunan laporan ilmiah, maupun media pembelajaran di kelas.


Contoh demonstrasi turunan simbolik dan integral numerik di EMT:


\>&diff(exp(-x^2), x)


    
                                           2
                                        - x
                                 - 2 x E
    

\>quad("exp(-x^2)", 0, 1)


    Function quad not found.
    Try list ... to find functions!
    Error in:
    quad("exp(-x^2)", 0, 1) ...
                           ^

