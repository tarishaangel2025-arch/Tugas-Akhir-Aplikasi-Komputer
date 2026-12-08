# Menggambar Plot 3D dengan EMT
Ini adalah pengantar untuk plot 3D di Euler. Kita memerlukan plot 3D untuk memvisualisasikan fungsi dari dua variabel.


Euler menggambar fungsi semacam itu menggunakan algoritma penyortiran (sorting algorithm) untuk menyembunyikan bagian yang ada di latar belakang. Secara umum, Euler menggunakan proyeksi sentral. Defaultnya adalah dari kuadran positif x-y menuju titik asal x=y=z=0, tetapi angle=0Â° memandang ke arah sumbu y. Sudut pandang (view angle) dan tinggi dapat diubah.


Euler dapat memplot:
- permukaan dengan pencahayaan (shading) dan garis tingkat (level lines) atau rentang tingkat,
- kumpulan titik (clouds of points),
- kurva berparameter,
- permukaan implisit.


Plot 3D dari suatu fungsi menggunakan plot3d. Cara termudah adalah dengan memplot ekspresi dalam x dan y. Parameter r menetapkan rentang plot di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom4Tarisha25030630078-001.png](images/TugasAplikom4Tarisha25030630078-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom4Tarisha25030630078-002.png](images/TugasAplikom4Tarisha25030630078-002.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang). Temukan rumusnya.


# Fungsi Dua Variabel (Functions of two Variables)

Untuk grafik suatu fungsi, gunakan:
- ekspresi sederhana dalam x dan y,
- nama fungsi dari dua variabel,
- atau matriks data.


Defaultnya adalah kisi kawat terisi (filled wire grid) dengan warna berbeda pada kedua sisinya. Perhatikan bahwa jumlah interval kisi default adalah 10, tetapi plot menggunakan jumlah default 40x40 persegi panjang untuk membangun permukaan. Hal ini dapat diubah.
- n=40, n=[40,40]: jumlah garis kisi di setiap arah
- grid=10, grid=[10,10]: jumlah garis kisi di setiap arah.


Kita menggunakan nilai default n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/TugasAplikom4Tarisha25030630078-003.png](images/TugasAplikom4Tarisha25030630078-003.png)

Interaksi pengguna dimungkinkan dengan parameter &gt;user. Pengguna dapat menekan tombol-tombol berikut:
- kiri, kanan, atas, bawah: mengubah sudut pandang
- +,-: memperbesar (zoom in) atau memperkecil (zoom out)
- a: menghasilkan anaglyph
- l: beralih menyalakan/mematikan sumber cahaya
- spasi (space): mereset ke default
- enter: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, title="Putar dengan tombol panah (tekan enter jika selesai)"):


![images/TugasAplikom4Tarisha25030630078-004.png](images/TugasAplikom4Tarisha25030630078-004.png)

Rentang plot untuk fungsi dapat ditentukan dengan a, b (rentang x), c, d (rentang y), r (bujur sangkar simetris di sekitar pusat), atau n (jumlah subinterval).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasAplikom4Tarisha25030630078-005.png](images/TugasAplikom4Tarisha25030630078-005.png)

Tampilan dapat diubah dalam banyak cara melalui distance, zoom, angle, dan height. Nilai default dapat diperiksa dengan view.


\>view


    [5,  2.6,  2,  0.4]

\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasAplikom4Tarisha25030630078-006.png](images/TugasAplikom4Tarisha25030630078-006.png)

\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20Â°,height=20Â°, center=[0.4,0,0],zoom=5):


    Variable Â not found!
    Error in degree
    Error in:
    plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20Â°,height=20Â°, cen ...
                                                 ^

\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50Â°, center=[0,0,-2],frame=3):


    Variable Â not found!
    Error in degree
    Error in:
    ... -y^2)",r=2,&lt;fscale,&lt;scale,distance=13,height=50Â°, center=[0,0 ...
                                                         ^

Plot polar juga tersedia dengan parameter polar=true.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar,fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasAplikom4Tarisha25030630078-007.png](images/TugasAplikom4Tarisha25030630078-007.png)

Parameter rotate memutar fungsi dalam x mengelilingi sumbu x (rotate=1) atau sumbu z (rotate=2).


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasAplikom4Tarisha25030630078-008.png](images/TugasAplikom4Tarisha25030630078-008.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasAplikom4Tarisha25030630078-009.png](images/TugasAplikom4Tarisha25030630078-009.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasAplikom4Tarisha25030630078-010.png](images/TugasAplikom4Tarisha25030630078-010.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasAplikom4Tarisha25030630078-011.png](images/TugasAplikom4Tarisha25030630078-011.png)

\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasAplikom4Tarisha25030630078-012.png](images/TugasAplikom4Tarisha25030630078-012.png)

# Plot Kontur (Contour Plots)

Untuk plot, Euler menambahkan garis kisi, atau menggunakan garis tingkat (level lines) dan rona satu warna (&gt;hue) atau warna spektral (&gt;spectral).


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin",\>contour,\>spectral,fscale=1,scale=1.1,angle=45Â°,height=20Â°):


    Variable Â not found!
    Error in degree
    Error in:
    ... ,&gt;contour,&gt;spectral,fscale=1,scale=1.1,angle=45Â°,height=20Â°) ...
                                                         ^

\>plot3d("exp(x\*y)",angle=100Â°,\>contour,color=green):


    Variable Â not found!
    Error in degree
    Error in:
    plot3d("exp(x*y)",angle=100Â°,&gt;contour,color=green): ...
                                 ^

\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasAplikom4Tarisha25030630078-013.png](images/TugasAplikom4Tarisha25030630078-013.png)

\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasAplikom4Tarisha25030630078-014.png](images/TugasAplikom4Tarisha25030630078-014.png)

\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1],\>spectral,angle=30Â°,grid=10,contourcolor=gray):


    Variable Â not found!
    Error in degree
    Error in:
    ... ^2+y^3",level=[-0.1,0.9;0,1],&gt;spectral,angle=30Â°,grid=10,cont ...
                                                         ^

\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasAplikom4Tarisha25030630078-015.png](images/TugasAplikom4Tarisha25030630078-015.png)

\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasAplikom4Tarisha25030630078-016.png](images/TugasAplikom4Tarisha25030630078-016.png)

# Plot Implisit (Implicit Plots)

Menunjukkan himpunan nol dari suatu fungsi dalam tiga variabel di mana f(x,y,z) = 0.


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasAplikom4Tarisha25030630078-017.png](images/TugasAplikom4Tarisha25030630078-017.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasAplikom4Tarisha25030630078-018.png](images/TugasAplikom4Tarisha25030630078-018.png)

# Plot Statistik (Statistical Plots)

\>x=-1:0.1:1; y=x'; z=x^2+y^2:


![images/TugasAplikom4Tarisha25030630078-019.png](images/TugasAplikom4Tarisha25030630078-019.png)

\>xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05:


![images/TugasAplikom4Tarisha25030630078-020.png](images/TugasAplikom4Tarisha25030630078-020.png)

\>plot3d(xa,ya,z,bar=true):


![images/TugasAplikom4Tarisha25030630078-021.png](images/TugasAplikom4Tarisha25030630078-021.png)

# Uraian Materi Teori Kalkulus Multivariabel: Grafik dan Plot 3D

1. Konsep Permukaan dalam Ruang Tiga Dimensi (3D) Dalam kalkulus
multivariabel, grafik fungsi dua variabel z = f(x, y)
merepresentasikan suatu permukaan di dalam ruang tiga dimensi
berkoordinat Cartesian (x, y, z). Bidang x dan y bertindak sebagai
domain fungsi, sedangkan z menyatakan tinggi atau nilai fungsi pada
titik tersebut.


2. Permukaan Kuadrik (Quadric Surfaces) Permukaan kuadrik adalah
grafik persamaan derajat kedua dalam tiga variabel, dengan bentuk
umum: latex: Ax^2 + By^2 + Cz^2 + Dxy + Eyz + Fxz + Gx + Hy + Iz + J =
0 Contoh meliputi kerucut (cone), elipsoid (ellipsoid), paraboloid
eliptik, dan hiperboloid.


3. Kurva dan Permukaan Berparameter (Parametric Surfaces) Permukaan 3D
juga dapat dinyatakan dalam bentuk fungsi vektor berparameter: latex:
\vec{r}(u, v) = x(u, v)\hat{i} + y(u, v)\hat{j} + z(u, v)\hat{k} di
mana u dan v adalah parameter bebas yang mendefinisikan jangkauan
domain pada grid persegi panjang.


# Penyelesaian Masalah Menggambar Kurva/Grafik 3D dengan EMT

Contoh 1: Permukaan Pelana (Hyperbolic Paraboloid / Permukaan Pelana
Kuda) 


\>plot3d("x^2-y^2", r=2, n=50, \>contour, \>spectral, title="Permukaan Pelana (Hyperbolic Paraboloid)"):


![images/TugasAplikom4Tarisha25030630078-022.png](images/TugasAplikom4Tarisha25030630078-022.png)

Penjelasan Output: Grafik menampilkan permukaan berbentuk pelana kuda
yang melengkung ke atas pada sumbu x dan melengkung ke bawah pada
sumbu y, dilengkapi dengan garis kontur warna spektral untuk
menunjukkan elevasi ketinggian.


Contoh 2: Permukaan Gelombang Sinusoidal 3D 


\>plot3d("sin(x)\*cos(y)", -pi, pi, -pi, pi, \>hue, grid=12, color=blue, title="Gelombang Permukaan 3D"):


![images/TugasAplikom4Tarisha25030630078-023.png](images/TugasAplikom4Tarisha25030630078-023.png)

Penjelasan Output: Grafik menunjukkan pola puncak dan lembah
bergelombang secara periodik dalam domain dua dimensi dengan
pencahayaan permukaan (hue) berwarna biru.


# Contoh Penyelesaian Soal Plot 3D Tambahan dari Buku Referensi

Kalkulus


Contoh Soal 3: Permukaan Kerucut (Cone Surface) 


\>plot3d("sqrt(x^2+y^2)", r=3, n=60, \>contour, \>spectral, title="Grafik Permukaan Kerucut: f(x, y) = \\sqrt{x^2 + y^2}"):


![images/TugasAplikom4Tarisha25030630078-024.png](images/TugasAplikom4Tarisha25030630078-024.png)

Penjelasan Output: Grafik menampilkan permukaan kerucut melingkar yang
puncaknya berpusat di titik asal (0,0,0) dan membuka ke arah atas
seiring bertambahnya nilai radius. Penggunaan parameter &gt;contour dan
&gt;spectral memperjelas tingkat elevasi ketinggian (z) dengan gradasi
warna dari biru ke merah.


Contoh Soal 4: Permukaan Lonceng Gaussian (Gaussian Bell Curve /
Normal Distribution 2D) 


\>plot3d("exp(-(x^2+y^2))", r=2, n=80, \>hue, \>contour, color=blue, title="Fungsi Gaussian 2D: f(x, y) = e^{-(x^2+y^2)}"):


![images/TugasAplikom4Tarisha25030630078-025.png](images/TugasAplikom4Tarisha25030630078-025.png)

Penjelasan Output: Grafik menghasilkan bentuk permukaan seperti
lonceng simetris yang memiliki nilai maksimum 1 pada titik pusat (0,0)
dan melandai mendekati nol pada bagian tepi domain. Efek bayangan
cahaya (&gt;hue) memberikan ilusi lengkungan 3D yang halus.


Contoh Soal 5: Permukaan Gelombang Sinusoidal Ganda (Ripple Wave) 


\>plot3d("sin(x)\*sin(y)", -pi, pi, -pi, pi, grid=15, \>hue, \>contour, title="Gelombang Permukaan: f(x, y) = \\sin(x)\\sin(y)"):


![images/TugasAplikom4Tarisha25030630078-026.png](images/TugasAplikom4Tarisha25030630078-026.png)

Penjelasan Output: Grafik menunjukkan pola riak air (ripple) berupa bukit dan lembah yang tersusun secara periodik 
di seluruh bidang xy. Garis kontur membantu memetakan garis-garis ketinggian yang sama pada puncak 
dan dasar gelombang secara presisi.


