# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik
(eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Silakan Anda plot kurva fungsi di atas!


Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Silakan Anda plot kurva fungsi di atas!


\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya
hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasAplikom5Tarisha25030630078-001.png](images/TugasAplikom5Tarisha25030630078-001.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$30.30852448295852$$![images/TugasAplikom5Tarisha25030630078-004.png](images/TugasAplikom5Tarisha25030630078-004.png)

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/TugasAplikom5Tarisha25030630078-005.png](images/TugasAplikom5Tarisha25030630078-005.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan
komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik
fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.
* Penyelesaian Latihan: Berbagai Jenis Fungsi dan Komposisinya


Sesuai instruksi latihan, berikut dipilih 5 fungsi dengan tipe/bentuk yang berbeda dari buku kalkulus:
1. Fungsi Aljabar Berderajat Tinggi: f_1(x) = x^3 - 3x + 1
2. Fungsi Trigonometri: f_2(x) = \sin(x)
3. Fungsi Eksponensial: f_3(x) = e^x
4. Fungsi Logaritma: f_4(x) = \ln(x) (untuk x &gt; 0)
5. Fungsi Pecah (Rasional): f_5(x) = \frac{1}{x^2 + 1}


Mari kita definisikan fungsi-fungsi tersebut di EMT:


\>function f1(x) := x^3 - 3\*x + 1

\>function f2(x) := sin(x)

\>function f3(x) := exp(x)

\>function f4(x) := log(x)

\>function f5(x) := 1/(x^2 + 1)


Menghitung nilai fungsi untuk satu titik dan untuk vektor (misalnya x = 0, 1, 2):


\>f1(2), f1([0, 1, 2])


    3
    [1,  -1,  3]

\>f2(pi/2), f2([0, pi/4, pi/2])


    1
    [0,  0.707107,  1]

\>f3(1), f3([0, 1, 2])


    2.71828182846
    [1,  2.71828,  7.38906]

Contoh Komposisi 2 Fungsi (misalnya h1(x) = f1(f2(x)) dan h2(x) = f3(f5(x))):


\>function h1(x) := f1(f2(x))

\>function h2(x) := f3(f5(x))

\>h1(pi/4), h2(1)


    -0.767766952966
    1.6487212707

Menggambar Grafik Fungsi dan Komposisinya:


\>aspect(1.5);

\>plot2d("f1(x)", -2, 2, title="Grafik Fungsi Aljabar f1(x)"):


![images/TugasAplikom5Tarisha25030630078-006.png](images/TugasAplikom5Tarisha25030630078-006.png)

\>plot2d("f2(x)", -pi, pi, title="Grafik Fungsi Trigonometri f2(x)"):


![images/TugasAplikom5Tarisha25030630078-007.png](images/TugasAplikom5Tarisha25030630078-007.png)

\>plot2d("h1(x)", -pi, pi, color=red, title="Grafik Komposisi h1(x) = f1(f2(x))"):


![images/TugasAplikom5Tarisha25030630078-008.png](images/TugasAplikom5Tarisha25030630078-008.png)

# Fungsi Beberapa (Dua) Variabel

Sesuai instruksi, berikut dipilih fungsi dua variabel z = f(x, y) = x^2 - y^2 (permukaan pelana) dan z = \sin(x)\cos(y):


\>function fv1(x, y) := x^2 - y^2

\>function fv2(x, y) := sin(x)\*cos(y)


Visualisasi Grafik 3D untuk Fungsi Dua Variabel:


\>plot3d("x^2-y^2", r=2, \>contour, \>spectral, title="Grafik 3D z = x^2 - y^2"):


![images/TugasAplikom5Tarisha25030630078-009.png](images/TugasAplikom5Tarisha25030630078-009.png)

\>plot3d("sin(x)\*cos(y)", -pi, pi, -pi, pi, \>hue, grid=10, title="Grafik 3D z = sin(x)cos(y)"):


![images/TugasAplikom5Tarisha25030630078-010.png](images/TugasAplikom5Tarisha25030630078-010.png)

# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi
yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak
hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi
opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu
namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak
hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-013.png](images/TugasAplikom5Tarisha25030630078-013.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-015.png](images/TugasAplikom5Tarisha25030630078-015.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$maxima: showev('limit(cot(7*h)/cot(5*h),h,0))


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-017.png](images/TugasAplikom5Tarisha25030630078-017.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=  \frac{1}{24}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-024.png](images/TugasAplikom5Tarisha25030630078-024.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/TugasAplikom5Tarisha25030630078-031.png](images/TugasAplikom5Tarisha25030630078-031.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x  \right| }}=-1$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/TugasAplikom5Tarisha25030630078-036.png](images/TugasAplikom5Tarisha25030630078-036.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k   }$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/TugasAplikom5Tarisha25030630078-043.png](images/TugasAplikom5Tarisha25030630078-043.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung
nilai limit fungsi tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.
* Penyelesaian Latihan: Perhitungan Limit Berbagai Jenis Fungsi


Sesuai instruksi, kita pilih 5 fungsi berbeda dari buku Kalkulus untuk dihitung limitnya:


1. Fungsi Aljabar Rasional (Kasus f(x) mendekati c yang menghasilkan bentuk 0/0)


\>function f1(x) &= (x^2 - 9)/(x - 3)


    
                                     2
                                    x  - 9
                                    ------
                                    x - 3
    

\>$showev('limit(f1(x), x, 3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{x-3}}=6$$\>plot2d("f1(x)", 0, 6); plot2d(3, 6, \>points, style="ow", \>add):


![images/TugasAplikom5Tarisha25030630078-045.png](images/TugasAplikom5Tarisha25030630078-045.png)

Penjelasan: Melalui faktorisasi, diperoleh limitnya adalah 6. Grafik menunjukkan garis lurus kontinu dengan titik berlubang di x = 3.


2. Fungsi Trigonometri (Limit dasar)


\>function f2(x) &= sin(x)/x


    
                                    sin(x)
                                    ------
                                      x
    

\>$showev('limit(f2(x), x, 0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("f2(x)", -2\*pi, 2\*pi); plot2d(0, 1, \>points, style="ow", \>add):


![images/TugasAplikom5Tarisha25030630078-047.png](images/TugasAplikom5Tarisha25030630078-047.png)

Penjelasan: Limit dasar trigonometri ketika x menuju 0 adalah 1. Meskipun tidak terdefinisi di x = 0, grafik mendekati tinggi 1 dari kedua arah.


3. Fungsi Bentuk Akar (Mengalikan dengan sekawan)


\>function f3(x) &= (sqrt(x+1) - 1)/x


    
                               sqrt(x + 1) - 1
                               ---------------
                                      x
    

\>$showev('limit(f3(x), x, 0))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+1}-1}{x}}=\frac{1}{2}$$\>plot2d("f3(x)", -0.9, 2); plot2d(0, 1/2, \>points, style="ow", \>add):


![images/TugasAplikom5Tarisha25030630078-049.png](images/TugasAplikom5Tarisha25030630078-049.png)

Penjelasan: Limit dicari dengan mengalikan bentuk sekawan pada pembilang, menghasilkan 1/2 atau 0.5. Grafik mengonfirmasi nilai tersebut saat x mendekati 0.


4. Fungsi Eksponensial di Tak Hingga


\>function f4(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('limit(f4(x), x, inf))


$$\lim_{x\rightarrow \infty }{e^ {- x^2 }}=0$$\>plot2d("f4(x)", -3, 3):


![images/TugasAplikom5Tarisha25030630078-051.png](images/TugasAplikom5Tarisha25030630078-051.png)

Penjelasan: Ketika x menuju tak hingga, nilai -x^2 menjadi sangat negatif sehingga e^{-x^2} mendekati 0. Grafik asimtot terhadap sumbu-x di ujung kanan dan kiri.


5. Fungsi Rasional di Tak Hingga


\>function f5(x) &= (2\*x^3 + 5)/(x^3 - 1)


    
                                      3
                                   2 x  + 5
                                   --------
                                     3
                                    x  - 1
    

\>$showev('limit(f5(x), x, inf))


$$\lim_{x\rightarrow \infty }{\frac{2\,x^3+5}{x^3-1}}=2$$\>plot2d("f5(x)", 2, 20):


![images/TugasAplikom5Tarisha25030630078-053.png](images/TugasAplikom5Tarisha25030630078-053.png)

Penjelasan: Dengan membagi pembilang dan penyebut dengan pangkat tertinggi (x^3), diperoleh limitnya adalah 2. Grafik menunjukkan nilai fungsi yang semakin merata mendekati garis horizontal y = 2 untuk x yang sangat besar.


# Turunan Fungsi

Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n  -1}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut
benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema binomial.


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos   x$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah dua sudut.


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=  \frac{1}{x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda di komentar
ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada bagian
sebelumnya di atas.


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1  }{x^2}$$\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
     $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Maxima bermasalah dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Silakan Anda gambar kurva


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=  {\it infinity}$$Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}  \,\left(\log x+1\right)$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.
Tulis penjelasan Anda di komentar ini.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=  \frac{1}{\sqrt{1-x^2}}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=  \frac{1}{\cos ^2x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom5Tarisha25030630078-071.png](images/TugasAplikom5Tarisha25030630078-071.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc?


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3  \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3  \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+  7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/TugasAplikom5Tarisha25030630078-075.png](images/TugasAplikom5Tarisha25030630078-075.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$-0.2410081230863468$$![images/TugasAplikom5Tarisha25030630078-077.png](images/TugasAplikom5Tarisha25030630078-077.png)

![images/TugasAplikom5Tarisha25030630078-078.png](images/TugasAplikom5Tarisha25030630078-078.png)

![images/TugasAplikom5Tarisha25030630078-079.png](images/TugasAplikom5Tarisha25030630078-079.png)

\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/TugasAplikom5Tarisha25030630078-080.png](images/TugasAplikom5Tarisha25030630078-080.png)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut,
kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya
dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan
Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.
* Penyelesaian Latihan: Turunan Fungsi
Sesuai dengan instruksi, berikut dipilih 5 fungsi berbeda dari buku Kalkulus untuk ditentukan
turunannya menggunakan tiga cara (definisi limit, perintah diff, dan secara manual) serta memplot grafiknya.


1. Fungsi Aljabar: f_1(x) = x^2 - 4x


\>function f1(x) &= x^2 - 4\*x; $'f1(x)=f1(x)


$${\it f_1}\left(x\right)=x^2-4\,x$$A. Menentukan turunan dengan definisi limit:


\>df1\_lim &= limit((f1(x+h)-f1(x))/h, h, 0); $df1\_lim


    Variable df1 not found!
    Error in:
    df1_lim &amp;= limit((f1(x+h)-f1(x))/h, h, 0); $df1_lim ...
            ^

B. Menentukan turunan dengan perintah diff:


\>df1\_diff &= diff(f1(x), x); $df1\_diff


    Variable df1 not found!
    Error in:
    df1_diff &amp;= diff(f1(x), x); $df1_diff ...
             ^

C. Menentukan turunan secara manual (langkah demi langkah):
f1'(x) = limit(( (x+h)^2 - 4(x+h) - (x^2 - 4x) )/h, h, 0)
       = limit(( x^2 + 2xh + h^2 - 4x - 4h - x^2 + 4x )/h, h, 0)
       = limit(( 2xh + h^2 - 4h )/h, h, 0) = limit(2x + h - 4, h, 0) = 2x - 4
D. Grafik fungsi asli (biru) dan turunannya (merah):


\>aspect(1.5); plot2d(["f1(x)", "df1\_diff"], -2, 6, color=[blue, red], title="y = f1(x) (biru) dan y = f1'(x) (merah)"):


    Variable df1 not found!
    Use global variables or parameters for string evaluation.
    Error in expression: df1_diff
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

2. Fungsi Trigonometri: f_2(x) = \sin(3x)


\>function f2(x) &= sin(3\*x); $'f2(x)=f2(x)


$${\it f_2}\left(x\right)=\sin \left(3\,x\right)$$A. Menentukan turunan dengan definisi limit:


\>df2\_lim &= limit((f2(x+h)-f2(x))/h, h, 0); $df2\_lim


    Variable df2 not found!
    Error in:
    df2_lim &amp;= limit((f2(x+h)-f2(x))/h, h, 0); $df2_lim ...
            ^

B. Menentukan turunan dengan perintah diff:


\>df2\_diff &= diff(f2(x), x); $df2\_diff


    Variable df2 not found!
    Error in:
    df2_diff &amp;= diff(f2(x), x); $df2_diff ...
             ^

C. Menentukan turunan secara manual (langkah demi langkah):
f2'(x) = limit(( sin(3(x+h)) - sin(3x) )/h, h, 0)
       = limit(( 2*cos((3x+3h+3x)/2)*sin((3x+3h-3x)/2) )/h, h, 0)
       = limit(( 2*cos(3x + 1.5h)*sin(1.5h) )/h, h, 0)
Karena limit h-&gt;0 dari sin(1.5h)/h adalah 1.5, maka f2'(x) = 2*cos(3x)*1.5 = 3*cos(3x).
D. Grafik fungsi asli (biru) dan turunannya (merah):


\>plot2d(["f2(x)", "df2\_diff"], -pi, pi, color=[blue, red], title="y = f2(x) (biru) dan y = f2'(x) (merah)"):


    Variable df2 not found!
    Use global variables or parameters for string evaluation.
    Error in expression: df2_diff
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

3. Fungsi Eksponensial: f_3(x) = e^{2x}


\>function f3(x) &= E^(2\*x); $'f3(x)=f3(x)


$${\it f_3}\left(x\right)=e^{2\,x}$$A. Menentukan turunan dengan definisi limit:


\>df3\_lim &= limit(factor((f3(x+h)-f3(x))/h), h, 0); $df3\_lim


    Variable df3 not found!
    Error in:
    df3_lim &amp;= limit(factor((f3(x+h)-f3(x))/h), h, 0); $df3_lim ...
            ^

B. Menentukan turunan dengan perintah diff:


\>df3\_diff &= diff(f3(x), x): $df3\_diff


    Variable df3 not found!
    Error in:
    df3_diff &amp;= diff(f3(x), x): $df3_diff ...
             ^

C. Menentukan turunan secara manual (langkah demi langkah):
f3'(x) = limit(( E^(2(x+h)) - E^(2x) )/h, h, 0)
       = limit(( E^(2x)*(E^(2h) - 1) )/h, h, 0) = E^(2x) * limit((E^(2h)-1)/h, h, 0)
Karena limit h-&gt;0 dari (E^(2h)-1)/h adalah 2, maka f3'(x) = 2*E^(2x).
D. Grafik fungsi asli (biru) dan turunannya (merah):


\>plot2d(["f3(x)", "df3\_diff"], -1, 2, color=[blue, red], title="y = f3(x) (biru) dan y = f3'(x) (merah)"):


    Variable df3 not found!
    Use global variables or parameters for string evaluation.
    Error in expression: df3_diff
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

4. Fungsi Logaritma Natural: f_4(x) = \ln(x)


\>function f4(x) &= log(x); $'f4(x)=f4(x)


$${\it f_4}\left(x\right)=\log x$$A. Menentukan turunan dengan definisi limit:


\>df4\_lim &= limit((f4(x+h)-f4(x))/h, h, 0); $df4\_lim


    Variable df4 not found!
    Error in:
    df4_lim &amp;= limit((f4(x+h)-f4(x))/h, h, 0); $df4_lim ...
            ^

B. Menentukan turunan dengan perintah diff:


\>df4\_diff &= diff(f4(x), x); $df4\_diff


    Variable df4 not found!
    Error in:
    df4_diff &amp;= diff(f4(x), x); $df4_diff ...
             ^

C. Menentukan turunan secara manual (langkah demi langkah):
f4'(x) = limit(( ln(x+h) - ln(x) )/h, h, 0) = limit( ln( (x+h)/x ) / h, h, 0)
       = limit( ln( 1 + h/x ) / h, h, 0) = limit( (1/x)*ln( 1 + h/x ) / (h/x), h, 0)
Karena limit u-&gt;0 dari ln(1+u)/u adalah 1 (dengan u=h/x), maka f4'(x) = 1/x * 1 = 1/x.
D. Grafik fungsi asli (biru) dan turunannya (merah):


\>plot2d(["f4(x)", "df4\_diff"], 0.1, 4, color=[blue, red], title="y = f4(x) (biru) dan y = f4'(x) (merah)"):


    Variable df4 not found!
    Use global variables or parameters for string evaluation.
    Error in expression: df4_diff
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

5. Fungsi Rasional (Pecah): f_5(x) = \frac{1}{x^2 + 1}


\>function f5(x) &= 1/(x^2 + 1); $'f5(x)=f5(x)


$${\it f_5}\left(x\right)=\frac{1}{x^2+1}$$A. Menentukan turunan dengan definisi limit:


\>df5\_lim &= limit((f5(x+h)-f5(x))/h, h, 0); $df5\_lim


    Variable df5 not found!
    Error in:
    df5_lim &amp;= limit((f5(x+h)-f5(x))/h, h, 0); $df5_lim ...
            ^

B. Menentukan turunan dengan perintah diff:


\>df5\_diff &= diff(f5(x), x); $df5\_diff


    Variable df5 not found!
    Error in:
    df5_diff &amp;= diff(f5(x), x); $df5_diff ...
             ^

C. Menentukan turunan secara manual (langkah demi langkah):
f5'(x) = limit(( 1/((x+h)^2+1) - 1/(x^2+1) )/h, h, 0)
       = limit(( (x^2+1 - ((x+h)^2+1)) / (((x+h)^2+1)*(x^2+1)) )/h, h, 0)
       = limit(( -2xh - h^2 ) / (h * ((x+h)^2+1)*(x^2+1)), h, 0)
       = limit(( -2x - h ) / (((x+h)^2+1)*(x^2+1)), h, 0) = -2x / (x^2+1)^2.
D. Grafik fungsi asli (biru) dan turunannya (merah):


\>plot2d(["f5(x)", "df5\_diff"], -3, 3, color=[blue, red], title="y = f5(x) (biru) dan y = f5'(x) (merah)"):


    Variable df5 not found!
    Use global variables or parameters for string evaluation.
    Error in expression: df5_diff
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan
Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa
fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu
menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan
Teorema Dasar Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk
menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki
antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode
numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/TugasAplikom5Tarisha25030630078-091.png](images/TugasAplikom5Tarisha25030630078-091.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7  }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(  2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-  \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{  105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{  \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1  \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{  \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x  \right)}{2}$$Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


maxima: 'integrate(f(x),x,0,pi)


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasAplikom5Tarisha25030630078-100.png](images/TugasAplikom5Tarisha25030630078-100.png)

Integral tentu


maxima: 'integrate(f(x),x,0,pi)


dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x)
tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))


Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk
x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar
sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup
semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Tunjukkan kebenaran hasil di atas!


Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya
dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/TugasAplikom5Tarisha25030630078-103.png](images/TugasAplikom5Tarisha25030630078-103.png)

Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))


Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add):


![images/TugasAplikom5Tarisha25030630078-105.png](images/TugasAplikom5Tarisha25030630078-105.png)

\>b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x):


![images/TugasAplikom5Tarisha25030630078-106.png](images/TugasAplikom5Tarisha25030630078-106.png)

\>plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/TugasAplikom5Tarisha25030630078-107.png](images/TugasAplikom5Tarisha25030630078-107.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x): $a // menentukan absis titik potong kedua kurva secara eksak


    
                                      a
    

\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3  }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=  0.07581917135421037$$## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t):


![images/TugasAplikom5Tarisha25030630078-110.png](images/TugasAplikom5Tarisha25030630078-110.png)

\>plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/TugasAplikom5Tarisha25030630078-111.png](images/TugasAplikom5Tarisha25030630078-111.png)

\>function r(t) &= 1+sin(3\*t)/2: $'r(t)=r(t)


    
            r([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    [1, 1.014997750101248, 1.029982003239722, 1.044939274599006, 
    1.05985610364446, 1.0747190662368, 1.089514786712912, 
    1.10422994992305, 1.118851313213567, 1.133365718344415, 
    1.14776010333067, 1.162021514197434, 1.176137116637545, 
    1.190094207561581, 1.203880226529785, 1.217482767055615, 
    1.230889587770742, 1.244088623441454, 1.257067995826556, 
    1.269816024366985, 1.282321236697518, 1.294572378971135, 
    1.306558425986717, 1.318268591110984, 1.329692335985737, 
    1.340819380011667, 1.351639709600205, 1.362143587185071, 
    1.37232155998543, 1.382164468512753, 1.391663454813742, 
    1.400809970441889, 1.409595784150499, 1.41801298930026, 
    1.426054010974682, 1.433711612797009, 1.440978903442474, 
    1.447849342840024, 1.454316748057942, 1.460375298868068, 
    1.466019542983613, 1.471244400965849, 1.476045170795258, 
    1.480417532103036, 1.484357550059133, 1.48786167891333, 
    1.49092676518618, 1.493550050506925, 1.495729174095843, 
    1.49746217488879, 1.498747493302027, 1.499583972635738, 
    1.499970860114983, 1.499907807567145, 1.499394871735262, 
    1.498432514226959, 1.497021601099038, 1.495163402078079, 
    1.492859589417777, 1.490112236394023, 1.486923815439098, 
    1.483297195916649, 1.479235641539457, 1.474742807432315, 
    1.469822736842662, 1.464479857501934, 1.458718977640905, 
    1.4525452816626, 1.44596432547669, 1.438982031499539, 
    1.431604683324436, 1.423838920066784, 1.415691730389341, 
    1.407170446212898, 1.398282736118043, 1.38903659844396, 
    1.379440354090461, 1.369502639029735, 1.359232396534563, 
    1.348638869129968, 1.337731590275575, 1.326520375786132, 
    1.315015314997945, 1.303226761689157, 1.29116532476204, 
    1.278841858695708, 1.26626745377781, 1.253453426124026, 
    1.240411307494323, 1.227152834915152, 1.213689940116914, 
    1.200034738796209, 1.186199519712527, 1.172196733629194, 
    1.158038982108526, 1.143739006171271, 1.129309674830555, 
    1.114763973510631, 1.100114992360884, 1.085375914475572]
    

\>function fx(t) &= r(t)\*cos(t): $'fx(t)=fx(t)


    
            fx([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    [0.954992586021436, 0.9247420362361861, 0.900147412935627, 
    0.8791893115408899, 0.8608916593317348, 0.8446739002232604, 
    0.8301505554062715, 0.8170472996049308, 0.8051593226760514, 
    0.7943282347242815, 0.7844281951443227, 0.7753570668263947, 
    0.7670305041248, 0.7593778496063767, 0.7523391963649502, 
    0.7458632293948695, 0.7399056039662674, 0.7344277040141516, 
    0.7293956756273858, 0.7247796636776955, 0.7205532010952937, 
    0.7166927146408496, 0.7131771208251125, 0.7099874924612993, 
    0.7071067811865476, 0.7045195847889522, 0.702211950739701, 
    0.7001712092319455, 0.6983858304571887, 0.696845301935949, 
    0.6955400225533261, 0.6944612105965808, 0.6936008235975487, 
    0.6929514881816204, 0.6925064384421088, 0.6922594616127449, 
    0.6922048500157343, 0.6923373584288883, 0.6926521661509051, 
    0.6931448431551464, 0.6938113198140909, 0.6946478597528056, 
    0.6956510354532592, 0.6968177062844393, 0.6981449986779219, 
    0.6996302882062629, 0.701271183353554, 0.7030655107946853, 
    0.7050113020230788, 0.7071067811865476, 0.7093503540080314, 
    0.7117405976826982, 0.7142762516556432, 0.7169562091954681, 
    0.7197795096886299, 0.7227453315878279, 0.7258529859550163, 
    0.7291019105460465, 0.7324916643895746, 0.7360219228178334, 
    0.7396924729112347, 0.7435032093226449, 0.7474541304505951, 
    0.751545334933731, 0.755777018441515, 0.7601494707385958, 
    0.7646630730024199, 0.769318295375576, 0.7741156947360928, 
    0.7790559126704493, 0.7841396736354536, 0.7893677832963903, 
    0.7947411270299709, 0.8002606685816321, 0.8059274488676567, 
    0.8117425849134166, 0.8177072689198015, 0.8238227674505797, 
    0.8300904207340631, 0.8365116420730189, 0.8430879173572888, 
    0.8498208046740517, 0.856711934011099, 0.8637630070488885, 
    0.870975797037511, 0.8783521487550323, 0.8858939785439889, 
    0.8936032744230923, 0.901482096271464, 0.9095325760829627, 
    0.9177569182883868, 0.9261574001435499, 0.9347363721814085, 
    0.9434962587266112, 0.952439558470996, 0.9615688451087232, 
    0.9708867680298735, 0.9803960530714786, 0.9900995033250757, 
    1.000000000000001]([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 
    0.08, 0.09, 0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 
    0.19, 0.2, 0.21, 0.2200000000000001, 0.2300000000000001, 
    0.2400000000000001, 0.2500000000000001, 0.2600000000000001, 
    0.2700000000000001, 0.2800000000000001, 0.2900000000000001, 
    0.3000000000000001, 0.3100000000000001, 0.3200000000000001, 
    0.3300000000000001, 0.3400000000000001, 0.3500000000000001, 
    0.3600000000000002, 0.3700000000000002, 0.3800000000000002, 
    0.3900000000000002, 0.4000000000000002, 0.4100000000000002, 
    0.4200000000000002, 0.4300000000000002, 0.4400000000000002, 
    0.4500000000000002, 0.4600000000000002, 0.4700000000000003, 
    0.4800000000000003, 0.4900000000000003, 0.5000000000000002, 
    0.5100000000000002, 0.5200000000000002, 0.5300000000000002, 
    0.5400000000000003, 0.5500000000000003, 0.5600000000000003, 
    0.5700000000000003, 0.5800000000000003, 0.5900000000000003, 
    0.6000000000000003, 0.6100000000000003, 0.6200000000000003, 
    0.6300000000000003, 0.6400000000000003, 0.6500000000000004, 
    0.6600000000000004, 0.6700000000000004, 0.6800000000000004, 
    0.6900000000000004, 0.7000000000000004, 0.7100000000000004, 
    0.7200000000000004, 0.7300000000000004, 0.7400000000000004, 
    0.7500000000000004, 0.7600000000000005, 0.7700000000000005, 
    0.7800000000000005, 0.7900000000000005, 0.8000000000000005, 
    0.8100000000000005, 0.8200000000000005, 0.8300000000000005, 
    0.8400000000000005, 0.8500000000000005, 0.8600000000000005, 
    0.8700000000000006, 0.8800000000000006, 0.8900000000000006, 
    0.9000000000000006, 0.9100000000000006, 0.9200000000000006, 
    0.9300000000000006, 0.9400000000000006, 0.9500000000000006, 
    0.9600000000000006, 0.9700000000000006, 0.9800000000000006, 
    0.9900000000000007])
    

\>function fy(t) &= r(t)\*sin(t): $'fy(t)=fy(t)


    
            fy([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    fy([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 
    0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007])
    

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))): $'ds(t)=ds(t)


    
            ds([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    ds([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 0.1, 
    0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007])
    

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


$$\int_{0}^{2\,\pi}{{\it ds}\left(x\right)\;dx}$$Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>yhintegrate("ds(x)",0,2\*pi)


    Function yhintegrate not found.
    Try list ... to find functions!
    Error in:
    yhintegrate("ds(x)",0,2*pi) ...
                               ^

Spiral Logaritmik


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/TugasAplikom5Tarisha25030630078-113.png](images/TugasAplikom5Tarisha25030630078-113.png)

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=e^{a\,t}\,\cos t$$\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=e^{a\,t}\,\sin t$$\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


$${\it df}\left(t\right)=\sqrt{a^2+1}\,e^{a\,t}$$\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/TugasAplikom5Tarisha25030630078-118.png](images/TugasAplikom5Tarisha25030630078-118.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5  }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/TugasAplikom5Tarisha25030630078-121.png](images/TugasAplikom5Tarisha25030630078-121.png)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/TugasAplikom5Tarisha25030630078-123.png](images/TugasAplikom5Tarisha25030630078-123.png)

Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/TugasAplikom5Tarisha25030630078-124.png](images/TugasAplikom5Tarisha25030630078-124.png)

Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$![images/TugasAplikom5Tarisha25030630078-126.png](images/TugasAplikom5Tarisha25030630078-126.png)

Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/TugasAplikom5Tarisha25030630078-128.png](images/TugasAplikom5Tarisha25030630078-128.png)

Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+  36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}  }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2. 


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/TugasAplikom5Tarisha25030630078-131.png](images/TugasAplikom5Tarisha25030630078-131.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)  ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{  2}$$![images/TugasAplikom5Tarisha25030630078-134.png](images/TugasAplikom5Tarisha25030630078-134.png)

    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/TugasAplikom5Tarisha25030630078-135.png](images/TugasAplikom5Tarisha25030630078-135.png)

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=  2.337835372767141$$![images/TugasAplikom5Tarisha25030630078-138.png](images/TugasAplikom5Tarisha25030630078-138.png)

## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
                                r (t - sin(t))
    

\>y &= r\*(1-cos(t))


    
                                r (1 - cos(t))
    

Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1):


![images/TugasAplikom5Tarisha25030630078-139.png](images/TugasAplikom5Tarisha25030630078-139.png)

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1):


    Error : r*(t-sin(t))-sin(r*(t-sin(t))) does not produce a real or column vector
    
    Error generated by error() command
    
    adaptiveeval:
        error(f$|" does not produce a real or column vector"); 
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

\>  plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasAplikom5Tarisha25030630078-140.png](images/TugasAplikom5Tarisha25030630078-140.png)

\>  plot2d([2,ex(2)],[1,ey(2)],color=red,\>add):


![images/TugasAplikom5Tarisha25030630078-141.png](images/TugasAplikom5Tarisha25030630078-141.png)

\>  plot2d(ex(2),ey(2),\>points,\>add,color=red):


![images/TugasAplikom5Tarisha25030630078-142.png](images/TugasAplikom5Tarisha25030630078-142.png)

\>  plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasAplikom5Tarisha25030630078-143.png](images/TugasAplikom5Tarisha25030630078-143.png)

\>  plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add):


![images/TugasAplikom5Tarisha25030630078-144.png](images/TugasAplikom5Tarisha25030630078-144.png)

\>  plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


![images/TugasAplikom5Tarisha25030630078-145.png](images/TugasAplikom5Tarisha25030630078-145.png)

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)): $ds=trigsimp(ds) // elemen panjang kurva sikloid


    
                                   ds = ds
    

\>ds &= trigsimp(ds): $ds


    
                                      ds
    

\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(ds,r*(t-sin(t)),0,2*pi))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid sat ...
                                     ^

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    Illegal function result in map.
     %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    Try "trace errors" to inspect local variables after errors.
    romberg:
        if cols(y)==1 then return y*(b-a); endif;
    Error in:
    romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik ...
                             ^

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva



Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:


dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


Ini berarti bahwa vektor singgung


memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang
arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):


Nilai


disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


\>fx &= r\*cos(t); fy &=r\*sin(t):


![images/TugasAplikom5Tarisha25030630078-146.png](images/TugasAplikom5Tarisha25030630078-146.png)

\>&assume(t\>0,r\>0): s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t): s // elemen panjang kurva, panjang busur lingkaran (s)


    Maxima said:
    incorrect syntax: &amp; is not an infix operator
    ssume(t&gt;0,r&gt;0): s &amp;=
                      ^
    
    Error in:
    ... egrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t): s // elemen pan ...
                                                         ^

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r): // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r


![images/TugasAplikom5Tarisha25030630078-147.png](images/TugasAplikom5Tarisha25030630078-147.png)

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)): $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


    
                                      k
    

Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


(Silakan Anda turunkan rumus tersebut!)


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c: $y=f(x)


    
                                       3 r (t - sin(t))
                    r (1 - cos(t)) = --------------------
                                      3             3
                                     r  (t - sin(t))  + 1
    

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2): $'k(x)=k(x) // kelengkungan parabola 


    
                    k(r (t - sin(t))) = k(r (t - sin(t)))
    

\>function f(x) &= x^2+x+1: $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


    
                                                 3 r (t - sin(t))
            r (1 - cos(t)) = (r (1 - cos(t)) = --------------------)
                                                3             3
                                               r  (t - sin(t))  + 1
    

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2): $'k(x)=k(x) // kelengkungan parabola 


    Maxima said:
    Maxima encountered a Lisp error:
    
     Control stack exhausted (no more space for function call frames).
    This is probably due to heavily nested or infinitely recursive function
    calls, or a tail call that SBCL cannot or has not optimized away.
    
    PROCEED WITH CAUTION.
    
    Automatically continuing.
    To enable the Lisp debugger set *debugger-hook* to nil.
    
    Error in:
    ... f(x),x,2))/(1+diff(f(x),x)^2)^(3/2): $'k(x)=k(x)  ...
                                                         ^

Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]): plot2d("1/k(x)",-1.5,1,color=green,\>add):


    Error in return result.
    f:
        useglobal; return r*(1-cos(t)) = (r*(1-cos(t))= 3*r*(t-sin(t) ...
    Error in expression: f(x)
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


    Function k not found.
    Try list ... to find functions!
    Error in expression: -1/2+1/k(-1/2)*cos(x)
    adaptiveeval:
        sx=f$(t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


(Silakan Anda turunkan sendiri!)


Contoh 1:


Parabola 


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$b\,r\,\left(t-\sin t\right)+a\,r^2\,\left(t-\sin t\right)^2-r\,  \left(1-\cos t\right)+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    Maxima said:
    diff: second argument must be a variable; found r*(t-sin(t))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    Fx &amp;= diff(F(x,y),x), Fxx &amp;=diff(F(x,y),x,2), Fy &amp;=diff(F(x,y) ...
                        ^

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(r\,\left(t-\sin t\right)\right)=\frac{{\it Fx}^2\,{\it Fyy}+  {\it Fxx}\,{\it Fy}^2-2\,{\it Fx}\,{\it Fxy}\,{\it Fy}}{\left(  {\it Fy}^2+{\it Fx}^2\right)^{\frac{3}{2}}}$$Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


# Latihan

* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah integral tentu dengan batas-batas yang menarik (Anda
* tentukan sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar
* kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y= f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b,
* yakni


(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar
benda hasil perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari x=a sampai x=b dengan menggunakan rumus:


(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t), r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian
dengan t=t1, maka rumus di atas akan menjadi:


* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
*   a. koordinat Kartesius (persamaan y=f(x))
*   b. koordinat kutub ( r=r(theta))
*   c. persamaan parametrik x=x(t), y=y(t)
*   d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.
* * Penyelesaian Latihan Komprehensif: Integral dan Aplikasinya


1. INTEGRAL TENTU DAN ANTITURUNAN UNTUK 5 FUNGSI BERBEDA
Kita pilih 5 fungsi: f1(x)=x^2, f2(x)=sin(x), f3(x)=e^x, f4(x)=1/x, f5(x)=x*cos(x)


\>function f1(x) &= x^2; function f2(x) &= sin(x); function f3(x) &= exp(x); function f4(x) &= 1/x; function f5(x) &= x\*cos(x)


    
                      r (t - sin(t)) cos(r (t - sin(t)))
    

Menghitung antiturunan dan integral tentu pada batas pilihan masing-masing:


\>$showev('integrate(f1(x), x))


$$\int {r^2\,\left(t-\sin t\right)^2}{\;dr\,\left(t-\sin t\right)}=  \int {r^2\,\left(t-\sin t\right)^2}{\;dr\,\left(t-\sin t\right)}$$\>$showev('integrate(f1(x), x, 0, 3))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(r^2*(t-sin(t))^2,r*(t-sin(t)),0,3))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f1(x), x, 0, 3)) ...
                                       ^

\>$showev('integrate(f2(x), x, 0, pi))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(sin(r*(t-sin(t))),r*(t-sin(t)),0,pi))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f2(x), x, 0, pi)) ...
                                        ^

\>$showev('integrate(f3(x), x, 0, 1))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(E^(r*(t-sin(t))),r*(t-sin(t)),0,1))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f3(x), x, 0, 1)) ...
                                       ^

\>$showev('integrate(f4(x), x, 1, E))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(1/(r*(t-sin(t))),r*(t-sin(t)),1,E))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f4(x), x, 1, E)) ...
                                       ^

\>$showev('integrate(f5(x), x, 0, pi/2))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(r*(t-sin(t))*cos(r*(t-sin(t))),r*(t-sin(t)),0,pi/2))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f5(x), x, 0, pi/2)) ...
                                          ^

2. FUNGSI YANG TIDAK MEMILIKI ANTITURUNAN ELEMENTER (INTEGRAL NUMERIK)
Pilih 3 fungsi: g1(x)=e^{-x^2}, g2(x)=sin(x^2), g3(x)=sqrt(x^3+1)


\>function g1(x) &= exp(-x^2); function g2(x) &= sin(x^2); function g3(x) &= sqrt(x^3+1)


    
                                3             3
                          sqrt(r  (t - sin(t))  + 1)
    

Menghitung nilai integral tentu secara numerik dengan batas [0, 1]:


\>integrate("exp(-x^2)", 0, 1)


    0.746824132812

\>integrate("sin(x^2)", 0, 1)


    0.310268301723

\>integrate("sqrt(x^3+1)", 0, 1)


    1.11144797053

Menggambar grafik fungsi dan daerah integrasinya untuk g1(x):


\>x=linspace(0,1,100); plot2d(x, g1(x), \>bar, title="Daerah Integrasi g1(x)"); plot2d("exp(-x^2)", 0, 1, \>add):


![images/TugasAplikom5Tarisha25030630078-151.png](images/TugasAplikom5Tarisha25030630078-151.png)

3. LUAS DAERAH ANTARA DUA KURVA
Kurva y1 = x^2 dan y2 = x + 2 yang berpotongan di x = -1 dan x = 2


\>a=-1; b=2; x=linspace(a,b,100); xi=flipx(x):


![images/TugasAplikom5Tarisha25030630078-152.png](images/TugasAplikom5Tarisha25030630078-152.png)

\>plot2d(x, x+2, xmin=-2, xmax=3); plot2d("x^2", \>add):


![images/TugasAplikom5Tarisha25030630078-153.png](images/TugasAplikom5Tarisha25030630078-153.png)

\>plot2d(x|xi, (x+2)|(xi^2), \>filled, style="|", fillcolor=3, \>add, title="Luas Daerah Antara Dua Kurva"):


![images/TugasAplikom5Tarisha25030630078-154.png](images/TugasAplikom5Tarisha25030630078-154.png)

\>integrate("(x+2) - x^2", a, b)


    4.5

4. VOLUME BENDA PUTAR
Memutar kurva y = x^2 dari x = 0 sampai x = 2 mengelilingi sumbu x:
V = \int_0^2 \pi (x^2)^2 dx = \pi \int_0^2 x^4 dx


\>V\_val = pi \* integrate("(x^2)^2", 0, 2)


    Variable V not found!
    Error in:
    V_val = pi * integrate("(x^2)^2", 0, 2) ...
          ^

\>$float(V\_val)


$${\it V\_\_val}$$Visualisasi kurva yang diputar:


\>plot2d("x^2", 0, 2, title="Kurva y = x^2 yang Diputar Mengelilingi Sumbu X"):


![images/TugasAplikom5Tarisha25030630078-156.png](images/TugasAplikom5Tarisha25030630078-156.png)

5. PANJANG KURVA
Menghitung panjang kurva y = x^{3/2} dari x = 0 sampai x = 4


\>function cp(x) &= x^(3/2):


    
                                             3/2
                             (r (t - sin(t)))
    

![images/TugasAplikom5Tarisha25030630078-157.png](images/TugasAplikom5Tarisha25030630078-157.png)

\>$showev('integrate(sqrt(1 + diff(cp(x),x)^2), x, 0, 4))


    Maxima said:
    diff: second argument must be a variable; found r*(t-sin(t))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... v('integrate(sqrt(1 + diff(cp(x),x)^2), x, 0, 4)) ...
                                                         ^

\>$float(%)


6. KURVATUR (KELENGKUNGAN) DENGAN BERBAGAI REPRESENTASI
Contoh kurva lingkaran berjari-jari r = 2:
a. Kartesius: y = sqrt(4 - x^2)
b. Kutub: r(\theta) = 2
c. Parametrik: x(t) = 2\cos(t), y(t) = 2\sin(t)
d. Implisit: x^2 + y^2 - 4 = 0
Kurvatur lingkaran dengan jari-jari r adalah konstan: \kappa = 1/r = 1/2 = 0.5.


\>r\_val = 2; kappa = 1/r\_val


    Variable val not found!
    Error in:
    r_val = 2; kappa = 1/r_val ...
          ^

\>print("Nilai kurvatur lingkaran r=2 adalah:"): kappa


    Function print needs a scalar for x
    Error in:
    ... nt("Nilai kurvatur lingkaran r=2 adalah:"): kappa ...
                                                         ^

# Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh pengguanaan EMT dan
Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga
suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
* (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan
* simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik
maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/TugasAplikom5Tarisha25030630078-158.png](images/TugasAplikom5Tarisha25030630078-158.png)

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


$$\left[ A=2500.0 \right] $$![images/TugasAplikom5Tarisha25030630078-160.png](images/TugasAplikom5Tarisha25030630078-160.png)

Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasAplikom5Tarisha25030630078-162.png](images/TugasAplikom5Tarisha25030630078-162.png)

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/TugasAplikom5Tarisha25030630078-163.png](images/TugasAplikom5Tarisha25030630078-163.png)

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasAplikom5Tarisha25030630078-164.png](images/TugasAplikom5Tarisha25030630078-164.png)

\> 


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


![images/TugasAplikom5Tarisha25030630078-165.png](images/TugasAplikom5Tarisha25030630078-165.png)

# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


Satu-satunya solusi adalah


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.


Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal. 


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil
iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/TugasAplikom5Tarisha25030630078-166.png](images/TugasAplikom5Tarisha25030630078-166.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]:


![images/TugasAplikom5Tarisha25030630078-167.png](images/TugasAplikom5Tarisha25030630078-167.png)

\>x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh
iterasi di dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir
iterasi dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


![images/TugasAplikom5Tarisha25030630078-168.png](images/TugasAplikom5Tarisha25030630078-168.png)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x): $newton


    
                                    newton
    

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5: x=linspace(-r,r,501): Z=x+I\*x'; W=iterasi(newton,Z):


    The : allows only real arguments!
    Error in:
    r=1.5: x=linspace(-r,r,501): Z=x+I*x'; W=iterasi(newton,Z): ...
            ^

Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    Maxima said:
    solve: more unknowns than equations.
    Unknowns given :  
    [t,r]
    Equations given:  
    [r^3*(t-sin(t))^3-1]
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    z=&amp;solve(p)() ...
               ^

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal. 


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai
matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)):


    Variable W not found!
    Error in:
    C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1) ...
                        ^

\>  plot2d(none,-r,r,-r,r); plotrgb(C):


    Variable or function C not found.
    Error in:
      plot2d(none,-r,r,-r,r); plotrgb(C): ...
                                       ^

# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


    Maxima said:
    taylor: r*(t-sin(t)) cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    deret &amp;= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // baris ...
                                                 ^

Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi
mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar
vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3): // plot fungsi aslinya, e^x


![images/TugasAplikom5Tarisha25030630078-169.png](images/TugasAplikom5Tarisha25030630078-169.png)

\>plot2d(mxm2str("deret"),\>add,color=4:6); // plot ketiga deret taylor hampiran fungsi tersebut


    Maxima said:
    length: argument cannot be a symbol; found deret
     -- an error. To debug this try: debugmode(true);
    
    mxmeval:
        return evaluate(mxm(s));
    Try "trace errors" to inspect local variables after errors.
    mxm2str:
        n=mxmeval("length(VVV)");

Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.


\>$deret[3]


$${\it deret}_{3}$$\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4);


    deret is not a variable!
    Error in expression: deret[1]
     %ploteval:
        y0=f$(x[1],args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        u=u_(%ploteval(xx[#],t;args()));

\>$sum(sin(k\*x)/k,k,1,5)


$$\sin \left(r\,\left(t-\sin t\right)\right)+\frac{\sin \left(2\,r\,  \left(t-\sin t\right)\right)}{2}+\frac{\sin \left(3\,r\,\left(t-  \sin t\right)\right)}{3}+\frac{\sin \left(4\,r\,\left(t-\sin t  \right)\right)}{4}+\frac{\sin \left(5\,r\,\left(t-\sin t\right)  \right)}{5}$$Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


    Error : sin(r*(t-sin(t)))+sin(3*r*(t-sin(t)))/3+sin(5*r*(t-sin(t)))/5+sin(7*r*(t-sin(t)))/7+sin(9*r*(t-sin(t)))/9+sin(11*r*(t-sin(t)))/11+sin(13*r*(t-sin(t)))/13+sin(15*r*(t-sin(t)))/15+sin(17*r*(t-sin(t)))/17+sin(19*r*(t-sin(t)))/19+sin(21*r*(t-sin(t)))/21+sin(23*r*(t-sin(t)))/23+sin(25*r*(t-sin(t)))/25+sin(27*r*(t-sin(t)))/27+sin(29*r*(t-sin(t)))/29+sin(31*r*(t-sin(t)))/31+sin(33*r*(t-sin(t)))/33+sin(35*r*(t-sin(t)))/35+sin(37*r*(t-sin(t)))/37+sin(39*r*(t-sin(t)))/39+sin(41*r*(t-sin(t)))/41 does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasAplikom5Tarisha25030630078-172.png](images/TugasAplikom5Tarisha25030630078-172.png)

# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom. 


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


    Maxima said:
    diff: second argument must be a variable; found r*(t-sin(t))
    #0: diffat(expr=(r*(t-sin(t)))^(r*(t-sin(t))),x=[r*(t-sin(t)) = 1,1])
     -- an error. To debug this try: debugmode(true);
    
     %mxmevtable:
        return mxm("@expr,@var=@value")();
    Try "trace errors" to inspect local variables after errors.
    mxmtable:
        y[#,1]=%mxmevtable(expr,var,x[#]);

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{  1}{k+3^{k}}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1  }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1  }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1): $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1):


    Answering "Is -1+abs(-r*t+r*sin(t)) positive, negative or zero?" with "positive"
    Maxima said:
    sum: sum is divergent.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... k, 0, inf)=ev(sum(a*x^k, k, 0, inf),simpsum=true), &amp;forget(abs ...
                                                         ^

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{r^{k}\,\left(t-\sin t\right)^{k}}{k!}}=  \sum_{k=0}^{\infty }{\frac{r^{k}\,\left(t-\sin t\right)^{k}}{k!}}$$\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{r^{k}\,\left(t-  \sin t\right)^{k}}{k!}}}$$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


    Maxima said:
    taylor: r*(t-sin(t)) cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x= ...
                                 ^

\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


    Maxima said:
    taylor: r*(t-sin(t)) cannot be a variable.
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1 ...
                                  ^

# Kalkulus dengan EMT

Materi Kalkulus mencakup di antaranya:
- Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)
- Limit Fungsi,
- Turunan Fungsi,
- Integral Tak Tentu,
- Integral Tentu dan Aplikasinya,
- Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik (eksak).


## Uraian Materi Teori: Pendefinisian Fungsi

Dalam kalkulus, fungsi adalah pemetaan setiap elemen dari suatu himpunan (domain) ke himpunan lain (kodomain). Di dalam Euler Math Toolbox (EMT) bersama Maxima, fungsi dapat didefinisikan secara numerik menggunakan operator `:=` (untuk evaluasi cepat berbasis angka) atau secara simbolik menggunakan `&amp;=` (untuk manipulasi aljabar eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:
- Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),
- Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),
- Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),
- Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Misalkan kita akan mendefinisikan fungsi pecah:


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1), f(-2)


    1
    4

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasAplikom5Tarisha25030630078-184.png](images/TugasAplikom5Tarisha25030630078-184.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                 r (t - sin(t))
                              2 E
    

\>$f(E), $float(%)


$$2.0\,2.718281828459045^{r\,\left(t-\sin t\right)}$$![images/TugasAplikom5Tarisha25030630078-186.png](images/TugasAplikom5Tarisha25030630078-186.png)

\>function g(x) &= 3\*x+1


    
                             1 + 3 r (t - sin(t))
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                 r (t - sin(t))
                              2 E
    

\>plot2d("h(x)",-1,1):


    Error : h(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

# Menghitung Limit

## Uraian Materi Teori: Limit Fungsi

Limit menyatakan nilai yang didekati oleh suatu fungsi ketika variabel masukan mendekati suatu nilai tertentu. Secara formal, limit menyatakan bahwa nilai fungsi dapat dibuat sembarang dekat dengan suatu nilai dengan memilih variabel cukup dekat dengan titik acuannya. Perhitungan limit di EMT menggunakan fungsi `limit` dari Maxima.


Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 
     r*(t-sin(t))
    #0: showev(f='limit(sqrt(r^2*(t-sin(t))^2-3*r*(t-sin(t)))/(1+r*(t-sin(t))),r*(t-sin(t)),inf))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('limit(sqrt(x^2-3*x)/(x+1),x,inf)) ...
                                              ^

\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 
     r*(t-sin(t))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... imit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3) ...
                                                         ^

Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-187.png](images/TugasAplikom5Tarisha25030630078-187.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 
     r*(t-sin(t))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $limit(2*x*sin(x)/(1-cos(x)),x,0) ...
                                     ^

\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-188.png](images/TugasAplikom5Tarisha25030630078-188.png)

\>$showev('limit(sin(x)/x,x,0))


    Maxima said:
    limit: variable must be a symbol or subscripted symbol; found: 
     r*(t-sin(t))
    #0: showev(f='limit(sin(r*(t-sin(t)))/(r*(t-sin(t))),r*(t-sin(t)),0))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('limit(sin(x)/x,x,0)) ...
                                 ^

\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom5Tarisha25030630078-189.png](images/TugasAplikom5Tarisha25030630078-189.png)

# Turunan Fungsi

## Uraian Materi Teori: Turunan Fungsi

Turunan (derivatif) suatu fungsi menyatakan laju perubahan sesaat dari fungsi tersebut terhadap variabelnya. Berdasarkan definisi limit, turunan dirumuskan sebagai:


\> $showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(h+r\,\left(t-\sin t\right)\right)  ^2-r^2\,\left(t-\sin t\right)^2}{h}}=2\,r\,t-2\,r\,\sin t$$\>p &= expand((x+h)^2-x^2)|simplify; $p


$$h^2+2\,h\,r\,t-2\,h\,r\,\sin t$$\>q &=ratsimp(p/h); $q


$$h+2\,r\,t-2\,r\,\sin t$$\>$limit(q,h,0)


$$2\,r\,t-2\,r\,\sin t$$\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                             sinh(r (t - sin(t)))
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x)


$$0$$\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


    Error : f(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x)


    
            5 cos(2 r (t - sin(t))) - 2 r (t - sin(t))
                                                     sin(2 r (t - sin(t)))
    

\>function df(x) &=diff(f(x),x)


    Maxima said:
    diff: second argument must be a variable; found r*(t-sin(t))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    function df(x) &amp;=diff(f(x),x) ...
                                 ^

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]):


    Error : f(x) does not produce a real or column vector
    
    Error generated by error() command
    
     %ploteval:
        error(f$|" does not produce a real or column vector"); 
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

# Integral

## Uraian Materi Teori: Integral & Teorema Dasar Kalkulus

Integral tak tentu merupakan anti-turunan dari suatu fungsi, sedangkan integral tentu menghitung luas bersih di bawah kurva dalam interval [a, b]. Berdasarkan Teorema Dasar Kalkulus:


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {\left(r\,\left(t-\sin t\right)\right)^{n}}{\;dr\,\left(t-  \sin t\right)}=\frac{\left(r\,\left(t-\sin t\right)\right)^{1+n}}{1+  n}$$\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{1+r\,\left(t-\sin t\right)}}{\;dr\,\left(t-\sin t  \right)}=\log \left(1+r\,\left(t-\sin t\right)\right)$$\>$showev('integrate(sin(x),x,0,pi))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(sin(r*(t-sin(t))),r*(t-sin(t)),0,pi))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(sin(x),x,0,pi)) ...
                                      ^

\>plot2d("sin(x)",0,2\*pi):


![images/TugasAplikom5Tarisha25030630078-197.png](images/TugasAplikom5Tarisha25030630078-197.png)

\>function map f(x) &= E^(-x^2)


    
                                 2             2
                              - r  (t - sin(t))
                             E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- r^2\,\left(t-\sin t\right)^2 }}{\;dr\,\left(t-\sin t  \right)}=\int {e^ {- r^2\,\left(t-\sin t\right)^2 }}{\;dr\,\left(t-  \sin t\right)}$$\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


    Illegal function result in map.
    Error in:
    x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),&gt;bar); plot2d("f(x)",0,pi,&gt;a ...
                                     ^

\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    Illegal function result in map.
    Error in:
    0.1*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik E ...
                    ^

\>$showev('integrate(f(x),x,0,inf))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(E^-(r^2*(t-sin(t))^2),r*(t-sin(t)),0,inf))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f(x),x,0,inf)) ...
                                     ^

\>function f(x) &= x^x


    
                                        r (t - sin(t))
                        (r (t - sin(t)))
    

\>$showev('integrate(f(x),x,0,1))


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate((r*(t-sin(t)))^(r*(t-sin(t))),r*(t-sin(t)),0,1))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
     $showev('integrate(f(x),x,0,1)) ...
                                   ^

# Aplikasi Integral Tentu

## Uraian Materi Teori: Panjang Kurva & Luas Daerah

Panjang kurva halus pada interval [a, b] dirumuskan melalui integral dari norma vektor singgungnya, sedangkan aplikasi integral tentu mencakup perhitungan luas daerah di antara dua kurva.


\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add):


![images/TugasAplikom5Tarisha25030630078-199.png](images/TugasAplikom5Tarisha25030630078-199.png)

\>b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x):


![images/TugasAplikom5Tarisha25030630078-200.png](images/TugasAplikom5Tarisha25030630078-200.png)

\>plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add):


![images/TugasAplikom5Tarisha25030630078-201.png](images/TugasAplikom5Tarisha25030630078-201.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1)


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b)


    0.0758191713542

## Panjang Kurva

dengan r(t) = 1 + \frac{\sin(3t)}{2},\ 0\le t\le 2\pi.


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t):


![images/TugasAplikom5Tarisha25030630078-202.png](images/TugasAplikom5Tarisha25030630078-202.png)

\>plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom5Tarisha25030630078-203.png](images/TugasAplikom5Tarisha25030630078-203.png)

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(t\right)=1+\frac{\sin \left(3\,t\right)}{2}$$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=\cos t\,\left(1+\frac{\sin \left(3\,t\right)  }{2}\right)$$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=\sin t\,\left(1+\frac{\sin \left(3\,t\right)  }{2}\right)$$\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\frac{\sqrt{9+4\,\sin \left(3\,t\right)+4\,  \cos \left(6\,t\right)}}{2}$$\>integrate("ds(x)",0,2\*pi)


    9.0749467823

## Kurvatur (Kelengkungan) Kurva

## Uraian Materi Teori: Kurvatur Kurva

Kelengkungan (kurvatur) mengukur seberapa cepat kurva berbelok dari garis lurus, yang didefinisikan sebagai besar laju perubahan vektor singgung satuan terhadap panjang busur:


dengan R adalah radius lingkaran oskulasi. Untuk fungsi parametrik x=x(t) dan y=y(t), rumusnya adalah:


