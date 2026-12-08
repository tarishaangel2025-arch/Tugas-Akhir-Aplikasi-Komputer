# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan grafik 2D dengan
perangkat lunak EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).


## Grafik Dasar (Basic Plots)

Terdapat fungsi yang sangat mendasar untuk membuat plot. Terdapat koordinat layar (screen coordinates),
yang selalu berkisar dari 0 hingga 1024 pada setiap sumbu, terlepas dari apakah layar berbentuk persegi atau tidak.
Serta terdapat koordinat plot (plot coordinates), yang dapat diatur dengan setplot(). Pemetaan antara koordinat-koordinat
tersebut bergantung pada jendela plot saat ini. Sebagai contoh, fungsi bawaan shrinkwindow() menyisakan
ruang untuk label sumbu dan judul plot.


Pada contoh ini, kita menggambar beberapa garis acak dalam berbagai warna. Untuk detail mengenai
fungsi-fungsi ini, pelajari fungsi-fungsi inti dari EMT.


\>clg; // bersihkan layar

\>window(0,0,1024,1024); // gunakan seluruh jendela

\>setplot(0,1,0,1); // atur koordinat plot

\>hold on; // aktifkan mode timpa (overwrite mode)

\>n=100; X=random(n,2); Y=random(n,2);  // ambil titik-titik acak

\>colors=rgb(random(n),random(n),random(n)); // ambil warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // buat plot

\>hold off; // matikan mode timpa

\>insimg; // sisipkan ke dalam notebook


![images/TugasAplikom3Tarisha25030630078-001.png](images/TugasAplikom3Tarisha25030630078-001.png)

\>reset;


Menahan grafik (hold the graphics) sangat diperlukan, karena perintah plot() akan membersihkan
jendela plot.


Untuk membersihkan semua yang telah kita buat, kita menggunakan fungsi reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan (inset) di dalam plot lainnya. Hal ini dilakukan
dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan bahwa jendela ini tidak menyediakan ruang untuk
label sumbu di luar jendela plot. Kita perlu menambahkan sedikit margin sesuai kebutuhan. Perhatikan juga
bahwa kita menyimpan dan mengembalikan jendela penuh, serta menahan (hold) plot saat ini saat kita menggambar sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasAplikom3Tarisha25030630078-002.png](images/TugasAplikom3Tarisha25030630078-002.png)

\>hold off;

\>window(ow);


Sebuah plot dengan beberapa figur dapat dicapai dengan cara yang sama. Terdapat utilitas fungsi figure()
untuk keperluan ini.


## Aspek Plot (Plot Aspect)

Plot default menggunakan jendela plot berbentuk persegi. Anda dapat mengubahnya dengan fungsi
aspect(). Jangan lupa untuk mereset aspek tersebut nantinya. Anda juga dapat mengubah nilai default ini melalui
menu dengan memilih "Set Aspect" ke rasio aspek tertentu atau ke ukuran jendela grafik saat ini.


Namun, Anda juga dapat mengubahnya hanya untuk satu plot tertentu. Untuk melakukannya, ukuran area plot saat ini
diubah, dan jendela diatur sedemikian rupa sehingga label memiliki cukup ruang.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasAplikom3Tarisha25030630078-003.png](images/TugasAplikom3Tarisha25030630078-003.png)

\>aspect():


![images/TugasAplikom3Tarisha25030630078-004.png](images/TugasAplikom3Tarisha25030630078-004.png)

\>reset;


Fungsi reset() mengembalikan pengaturan default plot termasuk rasio aspek.


Plot 2D dalam Euler (2D Plots in Euler)


EMT Math Toolbox memiliki fitur plot dalam 2D, baik untuk data maupun fungsi. EMT menggunakan fungsi
plot2d. Fungsi ini dapat memplot fungsi dan data.


Memungkinkan juga untuk melakukan plotting di Maxima menggunakan Gnuplot atau di Python menggunakan Math Plot Lib.


Euler dapat membuat plot 2D dari:


* 
ekspresi

* 
fungsi, variabel, atau kurva berparameter,

* 
vektor nilai x-y,

* 
sekumpulan titik di bidang koordinat,

* 
kurva implisit dengan level atau wilayah level,

* 
fungsi kompleks.


Gaya plot mencakup berbagai gaya untuk garis dan titik, diagram batang (bar plots), dan plot diarsir (shaded plots).


Plot Ekspresi atau Variabel


Ekspresi tunggal dalam variabel "x" (misalnya "4*x^2") atau nama suatu fungsi (misalnya "f") akan menghasilkan
grafik dari fungsi tersebut.


Berikut adalah contoh paling mendasar, yang menggunakan rentang default dan menetapkan rentang y yang sesuai
agar pas dengan grafik fungsi tersebut.


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ":", plot akan disisipkan ke dalam
jendela teks. Jika tidak, tekan TAB untuk melihat plot jika jendela plot tertutup.


\>plot2d("x^2"):


![images/TugasAplikom3Tarisha25030630078-005.png](images/TugasAplikom3Tarisha25030630078-005.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasAplikom3Tarisha25030630078-006.png](images/TugasAplikom3Tarisha25030630078-006.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 30 baris


![images/TugasAplikom3Tarisha25030630078-007.png](images/TugasAplikom3Tarisha25030630078-007.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter terikat (assigned parameters) berikut:


* 
a,b: rentang x (default -2,2)

* 
c,d: rentang y (default: berskala otomatis mengikuti nilai)

* 
r: sebagai alternatif, radius di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (default 0,0)


\>plot2d("x^3-x",-1,2):


![images/TugasAplikom3Tarisha25030630078-008.png](images/TugasAplikom3Tarisha25030630078-008.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasAplikom3Tarisha25030630078-009.png](images/TugasAplikom3Tarisha25030630078-009.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasAplikom3Tarisha25030630078-010.png](images/TugasAplikom3Tarisha25030630078-010.png)

Alternatif selain titik dua adalah perintah insimg(lines), yang menyisipkan plot
sehingga menempati sejumlah baris teks tertentu.


Di dalam opsi, plot dapat diatur agar muncul:


* 
di jendela terpisah yang dapat diubah ukurannya,

* 
di dalam jendela notebook.


Lebih banyak gaya dapat dicapai dengan perintah plot khusus.


Bagaimanapun juga, tekan tombol tabulator untuk melihat plot jika tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada contoh ini, kita
memplot x^1 hingga x^4 ke dalam 4 bagian jendela. figure(0) mengembalikan jendela ke default.


\>reset;

\>figure(2,2):


![images/TugasAplikom3Tarisha25030630078-011.png](images/TugasAplikom3Tarisha25030630078-011.png)

\>for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasAplikom3Tarisha25030630078-012.png](images/TugasAplikom3Tarisha25030630078-012.png)

Dalam plot2d(), tersedia gaya alternatif dengan grid=x. Sebagai gambaran, kita
menampilkan berbagai gaya grid dalam satu figur (lihat perintah figure() di bawah).
Gaya grid=0 tidak disertakan karena tidak menampilkan grid maupun bingkai (frame).


\>figure(3,3):


![images/TugasAplikom3Tarisha25030630078-013.png](images/TugasAplikom3Tarisha25030630078-013.png)

\>for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasAplikom3Tarisha25030630078-014.png](images/TugasAplikom3Tarisha25030630078-014.png)

Jika argumen pada plot2d() berupa ekspresi yang diikuti oleh empat angka, maka
angka-angka tersebut adalah rentang x dan y untuk plot.


Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter terikat seperti a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan menggunakan label vertikal
untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasAplikom3Tarisha25030630078-015.png](images/TugasAplikom3Tarisha25030630078-015.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasAplikom3Tarisha25030630078-016.png](images/TugasAplikom3Tarisha25030630078-016.png)

Gambar-gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks disimpan di direktori yang sama
dengan notebook, secara default di dalam subdirektori bernama "images". Gambar-gambar tersebut juga
digunakan oleh ekspor HTML.


Anda dapat dengan mudah menandai gambar apa pun dan menyalinnya ke papan klip (clipboard) dengan Ctrl-C. Tentu saja,
Anda juga dapat mengekspor grafik saat ini menggunakan fungsi-fungsi di menu File.


Fungsi atau ekspresi dalam plot2d dievaluasi secara adaptif. Untuk kecepatan yang lebih tinggi, matikan
plot adaptif dengan &lt;adaptive dan tentukan jumlah subinterval dengan n=... Hal ini
biasanya hanya diperlukan dalam kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasAplikom3Tarisha25030630078-017.png](images/TugasAplikom3Tarisha25030630078-017.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasAplikom3Tarisha25030630078-018.png](images/TugasAplikom3Tarisha25030630078-018.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d mendeteksi galat ini, dan
mulai menggambar grafik segera setelah fungsi tersebut terdefinisi. Ini berlaku untuk semua fungsi yang
mengembalikan nilai NAN di luar rentang definisinya.


\>plot2d("log(x)",-0.1,2):


![images/TugasAplikom3Tarisha25030630078-019.png](images/TugasAplikom3Tarisha25030630078-019.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis sehingga
hasil tampilannya berupa jendela plot bujur sangkar (persegi). Perhatikan bahwa secara default, Euler menggunakan ruang persegi di dalam
jendela plot.


\>plot2d("x^3-x",\>square):


![images/TugasAplikom3Tarisha25030630078-020.png](images/TugasAplikom3Tarisha25030630078-020.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasAplikom3Tarisha25030630078-021.png](images/TugasAplikom3Tarisha25030630078-021.png)

Jika Anda memerlukan lebih banyak ruang untuk label sumbu y, panggil shrinkwindow() dengan parameter yang lebih kecil,
atau tentukan nilai positif untuk "smaller" di dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasAplikom3Tarisha25030630078-022.png](images/TugasAplikom3Tarisha25030630078-022.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasAplikom3Tarisha25030630078-023.png](images/TugasAplikom3Tarisha25030630078-023.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a: // definisikan ekspresi


![images/TugasAplikom3Tarisha25030630078-024.png](images/TugasAplikom3Tarisha25030630078-024.png)

\>plot2d(expr,-2,2): // plot dari -2 sampai 2


![images/TugasAplikom3Tarisha25030630078-025.png](images/TugasAplikom3Tarisha25030630078-025.png)

\>plot2d(expr,r=1,thickness=2): // plot dalam area persegi di sekitar (0,0)


![images/TugasAplikom3Tarisha25030630078-026.png](images/TugasAplikom3Tarisha25030630078-026.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // tambahkan plot lain


![images/TugasAplikom3Tarisha25030630078-027.png](images/TugasAplikom3Tarisha25030630078-027.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot dalam bentuk persegi panjang


![images/TugasAplikom3Tarisha25030630078-028.png](images/TugasAplikom3Tarisha25030630078-028.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // jaga agar plot tetap persegi


![images/TugasAplikom3Tarisha25030630078-029.png](images/TugasAplikom3Tarisha25030630078-029.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasAplikom3Tarisha25030630078-030.png](images/TugasAplikom3Tarisha25030630078-030.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasAplikom3Tarisha25030630078-031.png](images/TugasAplikom3Tarisha25030630078-031.png)

# Fungsi dalam Satu Parameter (Functions in one Parameter)

Fungsi plotting paling penting untuk grafik planar adalah plot2d().
Fungsi ini diimplementasikan dalam bahasa Euler di dalam file
"plot.e", yang dimuat saat awal program dijalankan.


Berikut adalah beberapa contoh penggunaan fungsi. Seperti biasa di
EMT, untuk fungsi yang bekerja pada fungsi atau ekspresi lain, Anda
dapat meneruskan parameter tambahan (selain x) yang bukan variabel
global ke fungsi tersebut menggunakan parameter titik koma (semicolon
parameters) atau dengan koleksi pemanggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // definisikan suatu fungsi

\>a=0.3; plot2d("f",0,1;a): // plot dengan a=0.3


![images/TugasAplikom3Tarisha25030630078-032.png](images/TugasAplikom3Tarisha25030630078-032.png)

\>plot2d("f",0,1;0.4): // plot dengan a=0.4


![images/TugasAplikom3Tarisha25030630078-033.png](images/TugasAplikom3Tarisha25030630078-033.png)

\>plot2d({{"f",0.2}},0,1): // plot dengan a=0.2


![images/TugasAplikom3Tarisha25030630078-034.png](images/TugasAplikom3Tarisha25030630078-034.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot dengan 0.1


![images/TugasAplikom3Tarisha25030630078-035.png](images/TugasAplikom3Tarisha25030630078-035.png)

\>function f(x) := x^3-x:

\>plot2d("f",r=1):


![images/TugasAplikom3Tarisha25030630078-036.png](images/TugasAplikom3Tarisha25030630078-036.png)

Berikut adalah ringkasan fungsi yang diterima:


* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik berdasarkan nama sebagai "f"

* 
fungsi simbolik cukup dengan nama f saja


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, namanya
saja sudah cukup.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasAplikom3Tarisha25030630078-037.png](images/TugasAplikom3Tarisha25030630078-037.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabel saja sudah cukup untuk
mem-plotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasAplikom3Tarisha25030630078-038.png](images/TugasAplikom3Tarisha25030630078-038.png)

\>function f(x) &= x^x:


    
                                       x
                                      x
    

![images/TugasAplikom3Tarisha25030630078-039.png](images/TugasAplikom3Tarisha25030630078-039.png)

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2):


![images/TugasAplikom3Tarisha25030630078-040.png](images/TugasAplikom3Tarisha25030630078-040.png)

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasAplikom3Tarisha25030630078-041.png](images/TugasAplikom3Tarisha25030630078-041.png)

Untuk gaya garis terdapat berbagai opsi:


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".

* 
color: Lihat di bawah untuk pilihan warna.

* 
thickness: Nilai default adalah 1.


Warna dapat dipilih sebagai salah satu warna default, atau sebagai warna
RGB.


* 
0..15: indeks warna default.

* 
konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow

* 
rgb(red,green,blue): parameter berupa bilangan real di rentang [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasAplikom3Tarisha25030630078-042.png](images/TugasAplikom3Tarisha25030630078-042.png)

Berikut adalah tampilan warna prasetel dari EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasAplikom3Tarisha25030630078-043.png](images/TugasAplikom3Tarisha25030630078-043.png)

Namun Anda dapat menggunakan warna apa saja.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasAplikom3Tarisha25030630078-044.png](images/TugasAplikom3Tarisha25030630078-044.png)

# Menggambar Beberapa Kurva pada Bidang Koordinat yang Sama

Mem-plot lebih dari satu fungsi (beberapa fungsi) ke dalam satu jendela dapat dilakukan dengan
berbagai cara. Salah satu metodenya adalah menggunakan &gt;add untuk beberapa panggilan plot2d pada semua panggilan, kecuali
panggilan yang pertama. Kita telah menggunakan fitur ini pada contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasAplikom3Tarisha25030630078-045.png](images/TugasAplikom3Tarisha25030630078-045.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasAplikom3Tarisha25030630078-046.png](images/TugasAplikom3Tarisha25030630078-046.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasAplikom3Tarisha25030630078-047.png](images/TugasAplikom3Tarisha25030630078-047.png)

Kita menambahkan titik potong dengan sebuah label (pada posisi "cl" untuk center left / tengah kiri), dan
menyisipkan hasilnya ke dalam notebook. Kita juga menambahkan judul ke plot tersebut.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>  
  color=[black,blue],style=["-","."], ...  
  grid=1);  

\>x0=solve("cos(x)-x",1):


    Closing bracket missing in function call!
    Error in:
    ... ,"x"],r=1.1,cx=0.5,cy=0.5, x0=solve("cos(x)-x",1): ...
                                                         ^

  plot2d(x0,x0,&gt;points,&gt;add,title="Intersection Demo");  ...  
  label("cos(x) = x",x0,x0,pos="cl",offset=20):  

Pada demo berikut, kita memplot fungsi sinc(x)=sin(x)/x serta ekspansi Taylor
orde ke-8 dan ke-16 dari fungsi tersebut. Kita menghitung ekspansi ini menggunakan Maxima melalui ekspresi simbolik.


Plot ini dilakukan dalam perintah multi-baris berikut dengan tiga panggilan ke plot2d().
Panggilan kedua dan ketiga memiliki flag &gt;add, yang membuat plot tersebut menggunakan
rentang sumbu dari plot sebelumnya.


Kita menambahkan sebuah kotak label (label box) yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


    Illegal parameter after named parameter!
    Error in:
    ...  x0=solve("cos(x)-x",1);  $taylor(sin(x)/x,x,0,4) ...
                                                         ^

\>plot2d("sinc(x)",0,4pi,color=green,thickness=2):


![images/TugasAplikom3Tarisha25030630078-048.png](images/TugasAplikom3Tarisha25030630078-048.png)

  plot2d(&amp;taylor(sin(x)/x,x,0,8),&gt;add,color=blue,style="--"); ...  
  plot2d(&amp;taylor(sin(x)/x,x,0,16),&gt;add,color=red,style="-.-"); ...  
  labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
    colors=[black,blue,red]):  

Pada contoh berikut, kita menghasilkan Polinomial Bernstein.


\>plot2d("(1-x)^10",0,1): // plot fungsi pertama


![images/TugasAplikom3Tarisha25030630078-049.png](images/TugasAplikom3Tarisha25030630078-049.png)

\>for i=1 to 10: plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add): end:


    Variable end not found!
    Error in:
    ... 0: plot2d("bin(10,i)*x^i*(1-x)^(10-i)",&gt;add): end: ...
                                                         ^

\>insimg;


![images/TugasAplikom3Tarisha25030630078-050.png](images/TugasAplikom3Tarisha25030630078-050.png)

Metode kedua adalah menggunakan sepasang matriks nilai x dan matriks nilai y
dengan ukuran yang sama.


Kita menghasilkan sebuah matriks nilai dengan satu Polinomial Bernstein pada setiap barisnya. Untuk
hal ini, kita cukup menggunakan vektor kolom dari i. Lihat bagian pengantar
tentang bahasa matriks untuk mempelajari detail lebih lanjut.


\>x=linspace(0,1,500):


![images/TugasAplikom3Tarisha25030630078-051.png](images/TugasAplikom3Tarisha25030630078-051.png)

\>n=10; k=(0:n)': // n adalah vektor baris, k adalah vektor kolom


![images/TugasAplikom3Tarisha25030630078-052.png](images/TugasAplikom3Tarisha25030630078-052.png)

\>y=bin(n,k)\*x^k\*(1-x)^(n-k): // y kemudian menjadi sebuah matriks


![images/TugasAplikom3Tarisha25030630078-053.png](images/TugasAplikom3Tarisha25030630078-053.png)

\>plot2d(x,y):


![images/TugasAplikom3Tarisha25030630078-054.png](images/TugasAplikom3Tarisha25030630078-054.png)

Perhatikan bahwa parameter warna (color) dapat berupa sebuah vektor. Dalam hal ini, setiap warna digunakan untuk setiap baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasAplikom3Tarisha25030630078-055.png](images/TugasAplikom3Tarisha25030630078-055.png)

Metode lain adalah menggunakan vektor ekspresi (string). Anda kemudian dapat menggunakan susunan warna (color array),
susunan gaya (array of styles), dan susunan ketebalan dengan panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasAplikom3Tarisha25030630078-056.png](images/TugasAplikom3Tarisha25030630078-056.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vektor ekspresi


![images/TugasAplikom3Tarisha25030630078-057.png](images/TugasAplikom3Tarisha25030630078-057.png)

Kita dapat memperoleh vektor semacam itu dari Maxima menggunakan makelist() dan mxm2str().  


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // buat list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // dapatkan vektor string dari vektor simbolik


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot fungsi-fungsi


![images/TugasAplikom3Tarisha25030630078-058.png](images/TugasAplikom3Tarisha25030630078-058.png)

Alternatif lainnya adalah menggunakan bahasa matriks dari Euler.


Jika suatu ekspresi menghasilkan matriks fungsi, dengan satu fungsi di setiap barisnya, semua
fungsi tersebut akan di-plot ke dalam satu grafik yang sama.


Untuk ini, gunakan parameter vektor dalam bentuk vektor kolom. Jika susunan warna ditambahkan,
warna tersebut akan digunakan untuk setiap baris plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasAplikom3Tarisha25030630078-059.png](images/TugasAplikom3Tarisha25030630078-059.png)

Ekspresi dan fungsi satu baris dapat membaca variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu menggunakan fungsi dengan parameter tambahan,
dan meneruskan parameter tersebut sebagai parameter titik koma.


Hati-hati untuk meletakkan semua parameter terikat di bagian akhir perintah plot2d. Pada
contoh ini, kita meneruskan a=5 ke fungsi f, yang kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a):

\>plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasAplikom3Tarisha25030630078-060.png](images/TugasAplikom3Tarisha25030630078-060.png)

Sebagai alternatif, gunakan koleksi pemanggilan (call collection) dengan nama fungsi dan semua parameter tambahan. Daftar khusus
ini disebut koleksi pemanggilan, dan itu adalah cara yang disukai untuk meneruskan argumen ke fungsi
yang dirinya sendiri diteruskan sebagai argumen ke fungsi lain.


Pada contoh berikut, kita menggunakan sebuah perulangan untuk memplot beberapa fungsi (lihat tutorial
tentang pemrograman untuk perulangan).


\>plot2d({{"f",1}},-10,10):


    Function f needs only 1 arguments (got 2)!
    Use: f (x) 
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasAplikom3Tarisha25030630078-061.png](images/TugasAplikom3Tarisha25030630078-061.png)

Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan bahasa matriks EMT.
Setiap baris matriks f(x,a) adalah satu fungsi. Selain itu, kita dapat mengatur warna untuk setiap baris
matriks. Klik ganda pada fungsi getspectral() untuk penjelasan lebih lanjut.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasAplikom3Tarisha25030630078-062.png](images/TugasAplikom3Tarisha25030630078-062.png)

## Label Teks (Text Labels)

Dekorasi sederhana dapat berupa:


* 
judul dengan title="..."

* 
label sumbu x dan y dengan xl="...", yl="..."

* 
label teks lain dengan label("...",x,y)


Perintah label akan menggambar ke dalam plot saat ini pada koordinat plot (x,y). Perintah ini dapat
menerima argumen posisi (positional argument).


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasAplikom3Tarisha25030630078-063.png](images/TugasAplikom3Tarisha25030630078-063.png)

\>expr := "log(x)/x"; ...  
\>  
  plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
  label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):  

Terdapat juga fungsi labelbox(), yang dapat menampilkan fungsi beserta teksnya. Fungsi ini menerima
vektor string dan warna, satu item untuk setiap fungsi.


\>function f(x) &= x^2\*exp(-x^2):


    
                                          2
                                    2  - x
                                   x  E
    

![images/TugasAplikom3Tarisha25030630078-064.png](images/TugasAplikom3Tarisha25030630078-064.png)

\>plot2d(&f(x),a=-3,b=3,c=-1,d=1):


![images/TugasAplikom3Tarisha25030630078-065.png](images/TugasAplikom3Tarisha25030630078-065.png)

\>plot2d(&diff(f(x),x),\>add,color=blue,style="--"):


![images/TugasAplikom3Tarisha25030630078-066.png](images/TugasAplikom3Tarisha25030630078-066.png)

\>labelbox(["function","derivative"],styles=["-","--"], ...  
\>  
    colors=[black,blue],w=0.4):  

Kotak ini secara default berjangkar di sudut kanan atas, tetapi &gt;left menjangkar ke sudut kiri atas.
Anda dapat memindahkannya ke tempat mana pun yang Anda suka. Posisi jangkar adalah sudut kanan atas
dari kotak tersebut, dan angka-angka diatur sebagai pecahan dari ukuran jendela grafik. Lebarnya
bersifat otomatis.


Untuk plot titik (point plots), kotak label juga berfungsi. Tambahkan parameter &gt;points, atau vektor flag,
satu untuk setiap label.


Pada contoh berikut, hanya ada satu fungsi. Jadi kita dapat menggunakan string alih-alih
vektor string. Kita mengatur warna teks menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints):


    The : allows only real arguments!
    Error in:
    ... "derivative"],styles=["-","--"], n=10; plot2d(0:n,bin(n,0:n),&gt; ...
                                                         ^

\>labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


    The : allows only real arguments!
    Error in:
    ... "derivative"],styles=["-","--"], n=10; plot2d(0:n,bin(n,0:n),&gt; ...
                                                         ^

Gaya plot ini juga tersedia di statplot(). Seperti pada plot2d(), warna dapat diatur
untuk setiap baris plot. Terdapat lebih banyak plot khusus untuk keperluan statistik (lihat
tutorial tentang statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasAplikom3Tarisha25030630078-067.png](images/TugasAplikom3Tarisha25030630078-067.png)

Fitur serupa adalah fungsi textbox().


Lebarnya secara default adalah lebar maksimum dari baris-baris teks, tetapi dapat juga diatur
oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x):


    
                                - x
                               E    sin(2 pi x)
    

![images/TugasAplikom3Tarisha25030630078-068.png](images/TugasAplikom3Tarisha25030630078-068.png)

\>plot2d("f(x)",0,2pi):


![images/TugasAplikom3Tarisha25030630078-069.png](images/TugasAplikom3Tarisha25030630078-069.png)

\>textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasAplikom3Tarisha25030630078-070.png](images/TugasAplikom3Tarisha25030630078-070.png)

Label teks, judul, kotak label, dan teks lainnya dapat berisi string Unicode (lihat
sintaks EMT untuk informasi lebih lanjut mengenai string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasAplikom3Tarisha25030630078-071.png](images/TugasAplikom3Tarisha25030630078-071.png)

Label pada sumbu x dan y dapat dibuat vertikal, begitu pula sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasAplikom3Tarisha25030630078-072.png](images/TugasAplikom3Tarisha25030630078-072.png)

## LaTeX

Anda juga dapat mem-plot rumus LaTeX jika Anda telah menginstal sistem LaTeX. Saya merekomendasikan
MiKTeX. Jalur (path) ke biner "latex" dan "dvipng" harus berada di dalam *system path*, atau
Anda harus mengatur LaTeX di menu opsi.


Perhatikan bahwa penguraian (parsing) LaTeX berjalan lambat. Jika Anda ingin menggunakan LaTeX dalam plot animasi, sebaiknya Anda
memanggil latex() sekali sebelum perulangan dan menggunakan hasilnya (berupa gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label sumbu x dan y, sebuah label, kotak label, dan
judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>  
  title=latex("\text{Function $\Phi$}"), ...  
  xl=latex("\phi"),yl=latex("\Phi(\phi)")); ...  

\>textbox( ...  
\>  


latex("\Phi(\phi) = e^{-\phi} \frac{\sin(\phi)}{\phi}"),x=0.8,y=0.5);
...


\>label(latex("\\Phi",color=blue),1,0.4):


    Closing bracket missing in function call!
    Error in:
    ... e, textbox( label(latex("\Phi",color=blue),1,0.4): ...
                                                         ^

Sering kali, kita menginginkan penspasian non-konformal dan label teks pada sumbu x. Kita dapat menggunakan xaxis()
dan yaxis() seperti yang akan ditunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan grid=4, lalu menambahkan
grid dengan ygrid() dan xgrid(). Pada contoh berikut, kita menggunakan tiga string LaTeX untuk
label pada sumbu x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks):


![images/TugasAplikom3Tarisha25030630078-073.png](images/TugasAplikom3Tarisha25030630078-073.png)

\>ygrid(-2:0.5:2,grid=6):


![images/TugasAplikom3Tarisha25030630078-074.png](images/TugasAplikom3Tarisha25030630078-074.png)

\>xgrid([0:2]\*pi,<ticks,grid=6):


![images/TugasAplikom3Tarisha25030630078-075.png](images/TugasAplikom3Tarisha25030630078-075.png)

\>xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasAplikom3Tarisha25030630078-076.png](images/TugasAplikom3Tarisha25030630078-076.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu menggunakan fungsi untuk vektor. Untuk


plot, hal ini sebenarnya tidak wajib. Namun untuk mendemonstrasikan bahwa vektorisasi


itu berguna, kita menambahkan beberapa titik kunci pada plot di x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita menggunakannya untuk


dua label dan sebuah kotak teks. Tentu saja, Anda hanya dapat menggunakan


LaTeX jika Anda telah menginstal LaTeX dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6):


    Function f needs at least 2 arguments!
    Use: f (x, y) 
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

\>plot2d([-1,0,1],f([-1,0,1]),\>points,\>add):


    Function f needs at least 2 arguments!
    Use: f (x, y) 
    Error in:
    plot2d([-1,0,1],f([-1,0,1]),&gt;points,&gt;add): ...
                               ^

\>label(latex("x^3"),0.72,f(0.72)); 

\>label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>  


latex("f(x)=\begin{cases} x^3 &amp; x&gt;0 \\ x^2 &amp; x \le 0\end{cases}"), ...
x=0.7,y=0.2):


## Interaksi Pengguna (User Interaction)

Ketika mem-plot suatu fungsi atau ekspresi, parameter &gt;user
memungkinkan pengguna untuk memperbesar (zoom) dan menggeser plot
menggunakan tombol kursor atau tetikus (mouse). Pengguna dapat:


* 
melakukan zoom dengan tombol + atau -

* 
menggeser plot dengan tombol kursor

* 
memilih jendela plot menggunakan tetikus

* 
mereset tampilan dengan tombol spasi (space)

* 
keluar dengan tombol Enter (return)


Tombol spasi akan mereset plot kembali ke jendela plot semula.


Saat mem-plot data, flag &gt;user akan langsung menunggu penekanan tombol
(key stroke).


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


    Closing bracket missing in function call!
    Error in:
    ... d({{"x^3-a*x",a=1}},&gt;user,title="Press any key!"): ...
                                                         ^

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>  
  title="+/- or cursor keys (return to exit)"):  

Contoh berikut mendemonstrasikan cara interaksi pengguna tingkat lanjut (lihat tutorial
tentang pemrograman untuk detailnya).


Fungsi bawaan mousedrag() menunggu kejadian (events) dari tetikus atau papan tik. Fungsi ini melaporkan status
tombol tetikus ditekan, tetikus digerakkan, tombol tetikus dilepas, dan penekanan tombol pada keyboard. Fungsi dragpoints()
memanfaatkan hal ini, dan memungkinkan pengguna menyeret (drag) titik apa pun dalam plot.


Kita memerlukan fungsi plot terlebih dahulu. Sebagai contoh, kita melakukan interpolasi pada 5 titik dengan
sebuah polinomial. Fungsi harus digambar ke dalam area plot yang tetap.


\>function plotf(xp,yp,select) ...


    endfunction
</pre>
<pre class="udf">      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang diteruskan ke evaluasi
fungsi interp(). Tanpa ini, kita harus menulis fungsi plotinterp() terlebih dahulu,
yang mengakses nilai-nilai secara global.


Sekarang kita menghasilkan beberapa nilai acak, dan membiarkan pengguna menyeret titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


Terdapat pula fungsi yang memplot fungsi lain bergantung pada vektor
parameter, dan membiarkan pengguna menyesuaikan parameter-parameter tersebut.


Pertama kita memerlukan fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b):


Lalu kita memerlukan nama untuk parameter, nilai awal, dan matriks rentang berukuran nx2,
serta secara opsional baris judul.


Terdapat penggeser interaktif (interactive sliders) yang dapat mengatur nilai oleh pengguna. Fungsi
dragvalues() menyediakan fasilitas ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>  
  heading="Drag these values:",hcolor=black):  

Dimungkinkan juga untuk membatasi nilai yang diseret menjadi bilangan bulat. Sebagai contoh, kita menulis
fungsi plot yang memplot polinomial Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    endfunction
</pre>
<pre class="udf">    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita mengizinkan derajat n bervariasi dari 0 hingga 20 dalam 20 tingkatan (stops). Hasil dari dragvalues()
digunakan untuk memplot sketsa dengan nilai n tersebut, dan untuk menyisipkan plot ke dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>  
   heading="Drag the value:"); ...  

\>plotf(nd):


    Variable or function nd not found.
    Error in:
    ... lues("plotf","degree",2,[0,20],20,y=0.8, plotf(nd): ...
                                                         ^

Berikut adalah demonstrasi sederhana dari fungsi tersebut. Pengguna dapat menggambar di atas jendela
plot, meninggalkan jejak berupa titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D (Styles of 2D Plots)

Secara default, EMT menghitung tanda tik (ticks) sumbu secara otomatis dan menambahkan label ke setiap tanda tik. Hal ini dapat
diubah dengan parameter grid. Gaya default sumbu dan label dapat
dimodifikasi. Selain itu, label dan judul dapat ditambahkan secara manual. Untuk mereset ke
gaya default, gunakan reset().


\>aspect():


![images/TugasAplikom3Tarisha25030630078-077.png](images/TugasAplikom3Tarisha25030630078-077.png)

\>figure(3,4):


![images/TugasAplikom3Tarisha25030630078-078.png](images/TugasAplikom3Tarisha25030630078-078.png)

\> figure(1): plot2d("x^3-x",grid=0): ... // tanpa grid, frame, atau sumbu


    The : allows only real arguments!
    Error in:
     figure(1): plot2d("x^3-x",grid=0): ... // tanpa grid, frame,  ...
              ^

\> figure(2); plot2d("x^3-x",grid=1): ... // sumbu x-y


    The : allows only real arguments!
    Error in:
     figure(2); plot2d("x^3-x",grid=1): ... // sumbu x-y ...
              ^

\> figure(3); plot2d("x^3-x",grid=2); ... // tanda tik default

\> figure(4); plot2d("x^3-x",grid=3); ... // sumbu x-y dengan label di dalam

\> figure(5); plot2d("x^3-x",grid=4); ... // tanpa tanda tik, hanya label

\> figure(6); plot2d("x^3-x",grid=5); ... // default, tetapi tanpa margin

\> figure(7); plot2d("x^3-x",grid=6); ... // sumbu saja

\> figure(8); plot2d("x^3-x",grid=7); ... // sumbu saja, tanda tik pada sumbu

\> figure(9); plot2d("x^3-x",grid=8); ... // sumbu saja, tanda tik lebih rapat pada sumbu

\> figure(10); plot2d("x^3-x",grid=9); ... // default, tanda tik kecil di dalam

\> figure(11); plot2d("x^3-x",grid=10); ...// tanpa tanda tik, sumbu saja

\> figure(0):


![images/TugasAplikom3Tarisha25030630078-079.png](images/TugasAplikom3Tarisha25030630078-079.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur bingkai menjadi
berwarna biru.


Jika Anda ingin membuat tanda tik sendiri, Anda dapat menggunakan style=0, dan menambahkan semuanya nanti.


\>aspect(1.5):


![images/TugasAplikom3Tarisha25030630078-080.png](images/TugasAplikom3Tarisha25030630078-080.png)

\>plot2d("x^3-x",grid=0): // plot


![images/TugasAplikom3Tarisha25030630078-081.png](images/TugasAplikom3Tarisha25030630078-081.png)

\>frame; xgrid([-1,0,1]); ygrid(0): // tambahkan frame dan grid


![images/TugasAplikom3Tarisha25030630078-082.png](images/TugasAplikom3Tarisha25030630078-082.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1):


![images/TugasAplikom3Tarisha25030630078-083.png](images/TugasAplikom3Tarisha25030630078-083.png)

\>textcolor(black): // atur warna teks menjadi hitam


![images/TugasAplikom3Tarisha25030630078-084.png](images/TugasAplikom3Tarisha25030630078-084.png)

\>title(latex("y=e^x")): // judul di atas plot


![images/TugasAplikom3Tarisha25030630078-085.png](images/TugasAplikom3Tarisha25030630078-085.png)

\>xlabel(latex("x")): // "x" untuk sumbu x


![images/TugasAplikom3Tarisha25030630078-086.png](images/TugasAplikom3Tarisha25030630078-086.png)

\>ylabel(latex("y"),\>vertical): // "y" vertikal untuk sumbu y


![images/TugasAplikom3Tarisha25030630078-087.png](images/TugasAplikom3Tarisha25030630078-087.png)

\>label(latex("(0,1)"),0,1,color=blue): // beri label pada suatu titik


![images/TugasAplikom3Tarisha25030630078-088.png](images/TugasAplikom3Tarisha25030630078-088.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame):


![images/TugasAplikom3Tarisha25030630078-089.png](images/TugasAplikom3Tarisha25030630078-089.png)

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasAplikom3Tarisha25030630078-090.png](images/TugasAplikom3Tarisha25030630078-090.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc" berarti
lower center (bawah tengah). Perintah ini mengatur posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square):


    Function f needs at least 2 arguments!
    Use: f (x, y) 
    Error in:
    plot2d(f,-1,1,&gt;square): ...
            ^

\>x0=fmin(f,0,1): // hitung titik minimum


    Function f needs at least 2 arguments!
    Use: f (x, y) 
    Error in:
    x0=fmin(f,0,1): // hitung titik minimum ...
             ^

\>label("Rel. Min.",x0,f(x0),pos="lc"): // tambahkan label di sana


![images/TugasAplikom3Tarisha25030630078-091.png](images/TugasAplikom3Tarisha25030630078-091.png)

Terdapat pula kotak teks (text boxes).


\>plot2d(&f(x),-1,1,-2,2): // fungsi


![images/TugasAplikom3Tarisha25030630078-092.png](images/TugasAplikom3Tarisha25030630078-092.png)

\>plot2d(&diff(f(x),x),\>add,style="--",color=red): // turunan


![images/TugasAplikom3Tarisha25030630078-093.png](images/TugasAplikom3Tarisha25030630078-093.png)

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label


![images/TugasAplikom3Tarisha25030630078-094.png](images/TugasAplikom3Tarisha25030630078-094.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasAplikom3Tarisha25030630078-095.png](images/TugasAplikom3Tarisha25030630078-095.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray):


![images/TugasAplikom3Tarisha25030630078-096.png](images/TugasAplikom3Tarisha25030630078-096.png)

\> plot2d("x^3-x",grid=1):


![images/TugasAplikom3Tarisha25030630078-097.png](images/TugasAplikom3Tarisha25030630078-097.png)

\> settitle("y=x^3-x",color=black):


![images/TugasAplikom3Tarisha25030630078-098.png](images/TugasAplikom3Tarisha25030630078-098.png)

\> label("x",2,0,pos="bc",color=gray):


![images/TugasAplikom3Tarisha25030630078-099.png](images/TugasAplikom3Tarisha25030630078-099.png)

\> label("y",0,6,pos="cl",color=gray):


![images/TugasAplikom3Tarisha25030630078-100.png](images/TugasAplikom3Tarisha25030630078-100.png)

\> reset():


![images/TugasAplikom3Tarisha25030630078-101.png](images/TugasAplikom3Tarisha25030630078-101.png)

Untuk kontrol yang lebih optimal lagi, sumbu x dan sumbu y dapat dibuat secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi
memerlukan ruang untuk label di luar jendela plot. Gunakan shrinkwindow() atau
reset() untuk mengembalikan ke pengaturan default.


\>fullwindow:


![images/TugasAplikom3Tarisha25030630078-102.png](images/TugasAplikom3Tarisha25030630078-102.png)

\> gridstyle(color=darkgray,textcolor=darkgray):


![images/TugasAplikom3Tarisha25030630078-103.png](images/TugasAplikom3Tarisha25030630078-103.png)

\> plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame):


![images/TugasAplikom3Tarisha25030630078-104.png](images/TugasAplikom3Tarisha25030630078-104.png)

\> xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis):


![images/TugasAplikom3Tarisha25030630078-105.png](images/TugasAplikom3Tarisha25030630078-105.png)

\> yaxis(0,4,"y",style="-\>"):


![images/TugasAplikom3Tarisha25030630078-106.png](images/TugasAplikom3Tarisha25030630078-106.png)

\> yaxis(-2,1:4,\>left):


![images/TugasAplikom3Tarisha25030630078-107.png](images/TugasAplikom3Tarisha25030630078-107.png)

\> yaxis(2,2^(-2:2),style=".",<left):


![images/TugasAplikom3Tarisha25030630078-108.png](images/TugasAplikom3Tarisha25030630078-108.png)

\> labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2):


![images/TugasAplikom3Tarisha25030630078-109.png](images/TugasAplikom3Tarisha25030630078-109.png)

\> reset:


![images/TugasAplikom3Tarisha25030630078-110.png](images/TugasAplikom3Tarisha25030630078-110.png)

Berikut adalah contoh lain, di mana string Unicode digunakan dan sumbu
diletakkan di luar area plot.


\>aspect(1.5):


![images/TugasAplikom3Tarisha25030630078-111.png](images/TugasAplikom3Tarisha25030630078-111.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame):


![images/TugasAplikom3Tarisha25030630078-112.png](images/TugasAplikom3Tarisha25030630078-112.png)

\> xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero):


![images/TugasAplikom3Tarisha25030630078-113.png](images/TugasAplikom3Tarisha25030630078-113.png)

\> xgrid((0:0.5:2)\*pi,<ticks):


![images/TugasAplikom3Tarisha25030630078-114.png](images/TugasAplikom3Tarisha25030630078-114.png)

\> yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid):


![images/TugasAplikom3Tarisha25030630078-115.png](images/TugasAplikom3Tarisha25030630078-115.png)

\> labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left):


![images/TugasAplikom3Tarisha25030630078-116.png](images/TugasAplikom3Tarisha25030630078-116.png)

\> xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasAplikom3Tarisha25030630078-117.png](images/TugasAplikom3Tarisha25030630078-117.png)

# Mem-plot Data 2D (Plotting 2D Data)

Jika x dan y adalah vektor data, data ini akan digunakan sebagai koordinat x dan y dari suatu
kurva. Dalam hal ini, a, b, c, dan d, atau radius r dapat ditentukan, atau jendela plot
akan menyesuaikan secara otomatis dengan data. Sebagai alternatif, &gt;square dapat diatur untuk
menjaga rasio aspek persegi.


Mem-plot suatu ekspresi hanyalah sebuah bentuk singkatan dari plot data. Untuk plot data, Anda
memerlukan satu atau beberapa baris nilai x, dan satu atau beberapa baris nilai y. Dari rentang
dan nilai x tersebut, fungsi plot2d akan menghitung data untuk di-plot, secara default dengan
evaluasi fungsi secara adaptif. Untuk plot titik gunakan "&gt;points", untuk gabungan garis
dan titik gunakan "&gt;addpoints".


Namun Anda dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi.

* 
Matriks untuk x dan y di-plot baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasAplikom3Tarisha25030630078-118.png](images/TugasAplikom3Tarisha25030630078-118.png)

Data juga dapat di-plot sebagai titik-titik. Gunakan points=true untuk ini. Plot bekerja seperti
poligon, tetapi hanya menggambar bagian sudutnya saja.


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#",
* "..#", "#", "|".


Untuk mem-plot sekumpulan titik, gunakan &gt;points. Jika warna berupa vektor warna, setiap titik


akan mendapatkan warna yang berbeda. Untuk matriks koordinat dan vektor kolom, warna tersebut
berlaku untuk baris-baris matriks.


Parameter &gt;addpoints menambahkan titik ke segmen garis untuk plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // tambahkan titik


![images/TugasAplikom3Tarisha25030630078-119.png](images/TugasAplikom3Tarisha25030630078-119.png)

\>p=polyfit(xdata,ydata,1); // dapatkan garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // tambahkan plot garis


![images/TugasAplikom3Tarisha25030630078-120.png](images/TugasAplikom3Tarisha25030630078-120.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data pada dasarnya adalah poligon. Kita juga dapat mem-plot kurva atau kurva terarsir (filled curves).


* 
filled=true mengarsir area plot.

* 
style="...": Pilih dari "#", "/", "\", "\/".

* 
fillcolor: Lihat di atas untuk warna yang tersedia.


Warna arsiran ditentukan oleh argumen "fillcolor", dan &lt;outline opsional
mencegah penggambaran batas untuk semua gaya kecuali gaya default.


\>t=linspace(0,2pi,1000); // parameter untuk kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // arsir kurva

\>figure(0):


![images/TugasAplikom3Tarisha25030630078-121.png](images/TugasAplikom3Tarisha25030630078-121.png)

Pada contoh berikut, kita mem-plot sebuah elips terarsir dan dua heksagon terarsir menggunakan
kurva tertutup dengan 6 titik dengan gaya arsiran yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasAplikom3Tarisha25030630078-122.png](images/TugasAplikom3Tarisha25030630078-122.png)

\>t=linspace(0,2pi,6):


![images/TugasAplikom3Tarisha25030630078-123.png](images/TugasAplikom3Tarisha25030630078-123.png)

\>plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasAplikom3Tarisha25030630078-124.png](images/TugasAplikom3Tarisha25030630078-124.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasAplikom3Tarisha25030630078-125.png](images/TugasAplikom3Tarisha25030630078-125.png)

Contoh lain adalah septagon (segi tujuh), yang kita buat dengan 7 titik pada lingkaran satuan.


\>t=linspace(0,2pi,7):


![images/TugasAplikom3Tarisha25030630078-126.png](images/TugasAplikom3Tarisha25030630078-126.png)

\> plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


    Syntax error in expression, or unfinished expression!
    Error in:
    ... s(t),sin(t),r=1,&gt;filled,style="/",fillcolor=red): ...
                                                         ^

Berikut adalah himpunan nilai maksimum dari empat kondisi linear yang kurang dari atau
sama dengan 3. Ini adalah A[k].v&lt;=3 untuk semua baris A. Untuk mendapatkan sudut yang bagus, kita gunakan n yang
relatif besar.


\>A=[2,1;1,2;-1,0;0,-1]:


![images/TugasAplikom3Tarisha25030630078-127.png](images/TugasAplikom3Tarisha25030630078-127.png)

\>function f(x,y) := max([x,y].A'):

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasAplikom3Tarisha25030630078-128.png](images/TugasAplikom3Tarisha25030630078-128.png)

Poin utama dari bahasa matriks adalah kemampuannya untuk menghasilkan tabel
fungsi dengan mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t):


![images/TugasAplikom3Tarisha25030630078-129.png](images/TugasAplikom3Tarisha25030630078-129.png)



Kita sekarang memiliki vektor x dan nilai y. plot2d() dapat mem-plot nilai-nilai ini


sebagai kurva yang menghubungkan titik-titik tersebut. Plot dapat diarsir. Dalam hal ini,


ini menghasilkan tampilan yang bagus berkat aturan penggulungan (winding rule) yang digunakan untuk


pengarsiran.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasAplikom3Tarisha25030630078-130.png](images/TugasAplikom3Tarisha25030630078-130.png)

Vektor interval di-plot terhadap nilai x sebagai wilayah terarsir


antara nilai bawah dan atas dari interval tersebut.


Hal ini berguna untuk mem-plot galat (errors) dari suatu komputasi. Tetapi dapat


juga digunakan untuk mem-plot galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasAplikom3Tarisha25030630078-131.png](images/TugasAplikom3Tarisha25030630078-131.png)

Jika x adalah vektor terurut, dan y adalah vektor interval, maka plot2d akan mem-plot
rentang terarsir dari interval tersebut di bidang koordinat. Gaya pengarsirannya sama dengan gaya
pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasAplikom3Tarisha25030630078-132.png](images/TugasAplikom3Tarisha25030630078-132.png)

Dimungkinkan untuk mengarsir wilayah nilai untuk fungsi tertentu.
Untuk


ini, level harus berupa matriks 2xn. Baris pertama adalah batas bawah


dan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y";


# Uraian Materi (Teori) Grafik dan Kurva 2D

1. Konsep Dasar Grafik Fungsi 2D Grafik fungsi dua dimensi (2D) pada
bidang kartesius merepresentasikan hubungan antara variabel bebas x
dan variabel terikat y = f(x). Dalam Euler Math Toolbox (EMT), fungsi
utama yang digunakan untuk memvisualisasikan kurva atau data adalah
plot2d(). Grafik ini dapat menampilkan fungsi eksplisit, fungsi
implisit, kurva berparameter, maupun sekumpulan titik data diskrit.


2. Pengaturan Rentang dan Tampilan Plot Untuk mendapatkan visualisasi
kurva yang optimal, beberapa parameter penting dalam plot2d()
meliputi: - Rentang sumbu-x dan sumbu-y ditentukan melalui argumen
batas atau parameter terikat a, b, c, dan d. - Penggunaan flag &gt;square
untuk memastikan rasio aspek sumbu x dan y berbanding seimbang. -
Penggunaan parameter grid (seperti grid=6 atau grid=1) untuk mengatur
gaya garis grid dan bingkai koordinat.


# Penyelesaian Masalah Menggambar Kurva/Grafik Fungsi di EMT

Contoh 1: Grafik Fungsi Polinomial Berderajat Tiga 


\>plot2d("x^3-x", -2, 2, grid=6, title="Grafik Fungsi f(x) = x^3 - x", xl="x", yl="y"):


![images/TugasAplikom3Tarisha25030630078-133.png](images/TugasAplikom3Tarisha25030630078-133.png)

Penjelasan: Kurva menunjukkan fungsi polinomial kubik yang memotong
sumbu-x di tiga titik, yaitu x = -1, x = 0, dan x = 1. Grafik memiliki
titik balik maksimum lokal di sebelah kiri sumbu-y dan titik balik
minimum lokal di sebelah kanan sumbu-y, serta memanjang dari kuadran
ketiga ke kuadran pertama.


Contoh 2: Grafik Kombinasi Fungsi Trigonometri 


\>plot2d("sin(x)+cos(2\*x)", 0, 4\*pi, color=blue, thickness=2, title="Grafik F(x) = sin(x) + cos(2x)"):


![images/TugasAplikom3Tarisha25030630078-134.png](images/TugasAplikom3Tarisha25030630078-134.png)

Penjelasan: Kurva memperlihatkan pola gelombang periodik yang
berosilasi secara dinamis akibat gabungan frekuensi dasar dari sin(x)
dan frekuensi ganda dari cos(2x) dalam interval empat putaran penuh
(4\pi).


# Contoh Penyelesaian Soal Plot 2D Tambahan (Referensi Buku)

Soal 1: Grafik Fungsi Eksponensial Terdampar (Damped Oscillation) 


\>plot2d("exp(-x)\*sin(2\*pi\*x)", 0, 2\*pi, color=red, thickness=2, title="Osilasi Terdampar: f(x) = e^{-x} sin(2\\pi x)"):


![images/TugasAplikom3Tarisha25030630078-135.png](images/TugasAplikom3Tarisha25030630078-135.png)

Penjelasan: Grafik menghasilkan gelombang sinus yang amplitudo
getarannya semakin lama semakin mengecil (mendekati nol) seiring
bertambahnya nilai x akibat pengaruh faktor peluruhan eksponensial
e^{-x}.


Soal 2: Grafik Fungsi Rasional / Fungsi Sinc 


\>plot2d("sin(x)/x", -4\*pi, 4\*pi, color=green, thickness=2, title="Fungsi Sinc(x)"):


![images/TugasAplikom3Tarisha25030630078-136.png](images/TugasAplikom3Tarisha25030630078-136.png)

Penjelasan: Kurva simetris terhadap sumbu-y dengan nilai maksimum
puncak sebesar 1 pada titik x = 0 (mengikuti limit \lim_{x\to 0}
\frac{\sin(x)}{x} = 1), dan amplitudonya semakin mengecil secara
bergelombang menjauhi titik pusat.


Soal 3: Grafik Kurva Berparameter (Parameter Curve / Lissajous) 


\>t=linspace(0,2\*pi,1000); x=cos(3\*t); y=sin(4\*t); plot2d(x,y,title="Kurva Lissajous Parametrik");


Penjelasan: Perintah ini menghasilkan kurva tertutup berbentuk pola harmonik kompleks (kurva Lissajous) 
yang dibentuk oleh perpaduan gerak harmonik sederhana pada sumbu x dan y dengan perbandingan frekuensi 3:4.


