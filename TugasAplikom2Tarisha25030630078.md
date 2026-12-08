# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan
berbagai perhitungan terkait dengan materi atau topik dalam Aljabar.
Kegiatan yang harus Anda lakukan adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara
* meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris
* perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal
* Aljabar dari file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format
* LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik
* dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>p$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


    Variable p$ not found!
    Error in:
    p$&amp;6*x^(-3)*y^5*-7*x^2*y^(-9) ...
      ^

Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## Baris Perintah (The Command Line)

Sebuah baris perintah pada Euler terdiri dari satu atau beberapa
perintah Euler yang diikuti oleh tanda titik koma ";" atau koma ",".
Tanda titik koma mencegah pencetakan hasil. Tanda koma setelah
perintah terakhir dapat dihilangkan.


Baris perintah berikut hanya akan mencetak hasil dari ekspresi, bukan
penetapan variabel (assignments) atau perintah formatnya.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah
berikut mencetak kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dieksekusi sesuai urutan pengguna menekan tombol Enter
(Return). Jadi Anda akan mendapatkan nilai baru setiap kali
mengeksekusi baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "..." maka kedua baris tersebut akan
selalu dieksekusi secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga merupakan cara yang baik untuk membagi perintah yang panjang
menjadi dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk
membagi baris menjadi dua pada posisi kursor saat ini, atau Ctrl+Back
untuk menggabungkan baris kembali.


Untuk melipat (fold) semua baris ganda (multi-lines), tekan Ctrl+L.
Baris-baris berikutnya hanya akan terlihat jika salah satunya sedang
aktif (mendapat fokus). Untuk melipat satu multi-line saja, awali
baris pertama dengan "%+ ".


\>%+ x=4+5; ...  
\>    // Baris ini tidak akan terlihat setelah kursor berpindah dari baris ini


Baris yang diawali dengan %% akan sepenuhnya tidak terlihat
(tersembunyi).


    81

Euler mendukung perulangan (loops) di dalam baris perintah, selama
muat dalam satu baris tunggal atau multi-line. Di dalam program,
batasan ini tentu saja tidak berlaku. Untuk informasi lebih lanjut,
lihat pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Menggunakan multi-line diperbolehkan. Pastikan setiap baris diakhiri
dengan " ...".


\>x := 1.5; // komentar diletakkan di sini sebelum tanda ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional (percabangan) juga dapat bekerja.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat Anda mengeksekusi perintah, kursor dapat berada di posisi mana
saja pada baris perintah tersebut. Anda dapat kembali ke perintah
sebelumnya atau melompat ke perintah berikutnya menggunakan tombol
panah. Atau Anda dapat mengeklik bagian komentar di atas perintah
untuk menuju ke perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris, pasangan tanda
kurung buka dan tutup akan disorot (highlight). Perhatikan juga baris
status (status line). Setelah tanda kurung buka dari fungsi sqrt(),
baris status akan menampilkan teks bantuan untuk fungsi tersebut.
Eksekusi perintah dengan tombol Enter (Return).


\>sqrt(sin(10Â°)/cos(20Â°))


    Variable Â not found!
    Error in degree
    Error in:
    sqrt(sin(10Â°)/cos(20Â°)) ...
                 ^

Untuk melihat bantuan bagi perintah terbaru, buka jendela bantuan
dengan menekan F1. Di sana, Anda dapat memasukkan teks untuk dicari.
Pada baris kosong, bantuan untuk jendela bantuan akan ditampilkan.
Anda dapat menekan Escape untuk menghapus baris, atau untuk menutup
jendela bantuan.


Anda dapat mengeklik ganda pada perintah mana pun untuk membuka
bantuan perintah tersebut. Coba klik ganda pada perintah exp di bawah
ini pada baris perintah.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan
Ctrl-C dan Ctrl-V untuk ini. Untuk menandai teks, seret (drag) mouse
atau gunakan Shift bersamaan dengan tombol panah mana pun. Selain itu,
Anda juga dapat menyalin bagian dalam tanda kurung yang disorot.


## Sintaks Dasar (Basic Syntax)

Euler mengenali fungsi-fungsi matematika yang umum. Seperti yang telah
Anda lihat di atas, fungsi trigonometri bekerja dalam radian atau
derajat. Untuk mengonversi ke derajat, tambahkan simbol derajat
(dengan tombol F7) pada nilainya, atau gunakan fungsi rad(x). Fungsi
akar kuadrat disebut sqrt di Euler. Tentu saja, x^(1/2) juga bisa
digunakan.


Untuk menetapkan nilai variabel, gunakan "=" atau ":=". Demi
kejelasan, pengantar ini menggunakan bentuk yang kedua (:=). Spasi
tidak berpengaruh, namun spasi antar-perintah tetap diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";".
Tanda titik koma menahan tampilan output perintah. Di akhir baris
perintah, tanda "," diasumsikan secara otomatis jika ";" tidak
dituliskan.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk menuliskan ekspresi
matematika. Untuk memasukkan


Anda harus memasang tanda kurung dengan benar dan menggunakan / untuk
pecahan. Perhatikan sorotan tanda kurung sebagai bantuan. Perlu
dicatat bahwa konstanta Euler e dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti


Anda perlu memasukkannya dalam bentuk satu baris (line form).


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Berikan tanda kurung secara cermat pada sub-ekspresi yang perlu
dihitung terlebih dahulu. EMT membantu Anda dengan menyorot ekspresi
yang ditutup oleh tanda kurung tutup tersebut. Anda juga harus
menuliskan nama "pi" untuk huruf Yunani pi.


Hasil dari perhitungan ini adalah bilangan titik ambang (floating
point). Secara default, hasil dicetak dengan ketelitian sekitar 12
digit. Pada baris perintah berikut, kita juga mempelajari cara merujuk
pada hasil sebelumnya di dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Sebuah perintah Euler dapat berupa ekspresi atau perintah primitif.
Ekspresi tersusun atas operator dan fungsi. Jika perlu, ekspresi harus
memuat tanda kurung untuk memaksa urutan eksekusi yang benar. Jika
ragu, menambahkan tanda kurung adalah ide yang baik. Perhatikan bahwa
EMT menampilkan pasangan kurung buka dan tutup saat mengedit baris
perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik pada Euler meliputi:


 + operator plus atau tanda positif (uner)  

* 
operator minus atau tanda negatif (uner)
* *, / perkalian dan pembagian
* . perkalian matriks
* a^b perpangkatan untuk a positif atau b bilangan bulat (a**b juga
* berlaku)
* n! operator faktorial


dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin Anda perlukan (masih
banyak fungsi lainnya):


 sin,cos,tan,atan,asin,acos,rad,deg  



log,exp,log10,sqrt,logbase


bin,logbin,logfac,mod,floor,ceil,round,abs,sign


conj,re,im,arg,conj,real,complex


beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle


bitand,bitor,bitxor,bitnot


Beberapa perintah memiliki nama alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan untuk menggunakan tanda kurung biasa (round brackets) setiap kali ragu mengenai
urutan eksekusi! Contoh berikut tidak sama dengan (2^3)^4, yang merupakan
urutan bawaan untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya dengan urutan sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real (Real Numbers)

Tipe data utama di Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi biner (dual) internalnya memakan memori 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Teks)

Sebuah string di Euler didefinisikan dengan tanda petik dua "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan tanda | atau dengan +. Cara ini juga berlaku untuk angka,
yang dalam hal tersebut akan dikonversi menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengonversi angka menjadi string. Fungsi ini dapat menerima parameter
jumlah digit dan jumlah tempat desimal (0 untuk output rapat/dense), serta secara opsional
menyertakan satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Terdapat string khusus bernama none, yang tidak dicetak ke layar. Nilai ini dikembalikan oleh beberapa
fungsi ketika hasilnya tidak diperlukan. (Nilai ini dikembalikan secara otomatis jika
suatu fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengonversi string menjadi angka, cukup evaluasi string tersebut. Cara ini berlaku juga untuk
ekspresi matematika (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dilambangkan dengan [none]. Vektor-vektor string dapat
digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string ini menggunakan
kode UTF-8. Untuk membuat string seperti itu, gunakan u"..." dan salah satu entitas
HTML.


String Unicode dapat digabungkan seperti string lainnya.


I


Di dalam komentar, entitas yang sama seperti α, β, dan seterusnya dapat digunakan. Ini bisa menjadi
alternatif cepat selain LaTeX. (Detail lebih lanjut mengenai komentar ada di bawah).


Terdapat beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi
strtochar() akan mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah vektor berisi angka-angka kode Unicode. Fungsi kebalikannya adalah
chartoutf().


Fungsi utf() dapat menerjemahkan string yang berisi entitas di dalam sebuah variabel menjadi
string Unicode.


Penggunaan entitas numerik juga dimungkinkan.


## Nilai Boolean (Boolean Values)

Nilai Boolean direpresentasikan dengan 1=benar (true) atau 0=salah (false) di Euler.
String dapat dibandingkan, sama seperti angka.


\>2<1, "apel"<"banana"


    0
    1

"and" adalah operator "&amp;&amp;" dan "or" adalah operator "||", seperti pada bahasa
C. (Kata "and" dan "or" hanya dapat digunakan dalam kondisi untuk pernyataan "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengekstrak elemen-elemen tertentu dari sebuah
vektor. Pada contoh ini, kita menggunakan fungsi kondisional isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Output (Output Formats)

Format output bawaan (default) dari EMT mencetak 12 digit. Untuk memastikan bahwa
kita melihat format bawaan, kita atur ulang (reset) formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan presisi ganda (double) dengan sekitar 16
digit desimal. Untuk melihat jumlah digit sepenuhnya, gunakan perintah
"longestformat", atau gunakan operator "longest" untuk menampilkan hasil dalam
format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari sebuah bilangan double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format output dapat diubah secara permanen menggunakan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format bawaannya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja untuk vektor
dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk skalar adalah format(12). Namun ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format output yang paling penting:


 shortestformat shortformat longformat, longestformat  



format(length,digits) goodformat(length)


fracformat(length)


defformat


Ketelitian internal EMT adalah sekitar 16 tempat desimal, yang merupakan standar
IEEE. Angka-angka disimpan dalam format internal ini.


Namun format output EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Nilai bawaannya adalah defformat().


\>defformat; // default


Terdapat operator singkat yang hanya mencetak satu nilai. Operator "longest"
akan mencetak semua digit valid dari sebuah bilangan.


\>longest pi^2/2


          4.934802200544679 

Terdapat juga operator singkat untuk mencetak hasil dalam format pecahan. Kita
sudah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan cara biner untuk menyimpan bilangan, nilai 0.1
tidak akan direpresentasikan secara tepat. Galat (error) akan sedikit terakumulasi, seperti yang terlihat pada
perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun dengan "longformat" bawaan Anda tidak akan menyadarinya. Demi kenyamanan,
output untuk bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi (Expressions)

String atau nama variabel dapat digunakan untuk menyimpan ekspresi matematika, yang dapat dievaluasi
oleh EMT. Untuk melakukannya, gunakan tanda kurung setelah nama ekspresi. Jika Anda ingin menggunakan string
sebagai ekspresi, gunakan konvensi penamaan "fx" atau "fxy", dan seterusnya. Ekspresi memiliki prioritas
lebih tinggi dibandingkan fungsi.


Variabel global dapat digunakan dalam evaluasi tersebut.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditetapkan untuk x, y, dan z secara berurutan. Parameter tambahan
dapat disertakan menggunakan parameter yang ditetapkan nilainya (assigned parameters).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global, meskipun terdapat
variabel di dalam fungsi dengan nama yang sama. (Jika tidak demikian, evaluasi
ekspresi di dalam fungsi dapat memberikan hasil yang sangat membingungkan bagi pengguna yang
memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // menghitung 4\*3^2 bukan 5\*3^2


    36

Jika Anda ingin menggunakan nilai lain untuk "at" selain nilai globalnya, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, perlu dicatat bahwa koleksi pemanggilan (call collections, dibahas di bagian lain) dapat
memuat ekspresi. Jadi kita dapat membuat contoh di atas sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan layaknya fungsi.


Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama dengan ekspresi simbolik
global akan menghapus variabel ekspresi tersebut untuk menghindari kebingungan antara
ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Berdasarkan konvensi, ekspresi simbolik maupun numerik sebaiknya dinamai fx,
fxy, dan seterusnya. Skema penamaan ini sebaiknya tidak digunakan untuk fungsi.


\>fx &= diff(x^x,x); $&fx


Bentuk khusus dari suatu ekspresi memungkinkan variabel apa saja menjadi parameter tanpa nama
pada evaluasi ekspresi, tidak hanya "x", "y", dan sebagainya. Untuk itu, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan manipulasi ekspresi dalam variabel lain untuk fungsi-fungsi EMT
yang memerlukan ekspresi dalam "x".


Cara paling mendasar untuk mendefinisikan fungsi sederhana adalah dengan menyimpan rumusnya
ke dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x,
ekspresi tersebut dapat dievaluasi layaknya fungsi.


Seperti yang terlihat pada contoh berikut, variabel global terbaca selama
evaluasi berlangsung.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan nilainya saat evaluasi
menggunakan parameter yang ditetapkan (assigned parameter).


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus bersifat simbolik. Hal ini diperlukan jika ekspresi tersebut
memuat fungsi-fungsi yang hanya dikenali di kernel numerik, dan tidak ada di
Maxima.


# Matematika Simbolik (Symbolic Mathematics)

EMT mengerjakan matematika simbolik dengan bantuan Maxima. Untuk detailnya, mulailah dengan
tutorial berikut, atau telusuri referensi untuk Maxima. Pengguna mahir Maxima
perlu memperhatikan adanya perbedaan sintaks antara sintaks asli
Maxima dengan sintaks bawaan ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler menggunakan tanda &amp;. Setiap ekspresi
yang diawali dengan &amp; adalah ekspresi simbolik, yang dievaluasi dan dicetak oleh
Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat menangani
bilangan yang sangat besar.


\>$&44!


Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak.
Mari kita hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (begitu pula bagian
numerik dari EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik ganda pada fungsi tersebut. Misalnya, coba klik ganda
pada "&amp;binomial" di baris perintah sebelumnya. Ini akan membuka dokumentasi Maxima sebagaimana
disediakan oleh pembuat program tersebut.


Anda akan mengetahui bahwa bentuk berikut juga dapat bekerja.


\>$binomial(x,3) // C(x,3)


Jika Anda ingin mengganti x dengan nilai tertentu, gunakan kata kunci "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


Dengan begitu Anda dapat menggunakan solusi dari suatu persamaan ke dalam persamaan lainnya.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Penyebabnya adalah penanda
simbolik khusus di dalam string tersebut.


Seperti yang telah Anda lihat pada contoh-contoh sebelumnya dan berikutnya, jika Anda telah menginstal LaTeX,
Anda dapat mencetak ekspresi simbolik dengan LaTeX. Jika tidak, perintah berikut akan
mengeluarkan pesan galat (error).


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp; (atau Anda dapat menghilangkan &amp;)
sebelum perintah. Jangan jalankan perintah Maxima dengan tanda $ jika Anda belum menginstal
LaTeX.


\>$(3+x)/(x^2+1)


Ekspresi simbolik diurai (parsed) oleh Euler. Jika Anda memerlukan sintaks yang rumit dalam satu
ekspresi, Anda dapat mengapit ekspresi tersebut dalam tanda petik "...". Menggunakan lebih dari satu
ekspresi sederhana dimungkinkan, namun sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai kelengkapan, kami mencatat bahwa ekspresi simbolik dapat digunakan di dalam
program, tetapi harus diapit tanda petik. Selain itu, jauh lebih
efektif memanggil Maxima pada waktu kompilasi (compile time) jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


Sekali lagi, tanda % merujuk pada hasil perhitungan sebelumnya.


Untuk mempermudah, kita simpan solusinya ke dalam variabel simbolik.
Variabel simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


Input langsung perintah Maxima juga tersedia. Awali baris perintah
dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut
"mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda mahir menggunakan Maxima, Anda mungkin ingin memakai sintaks asli
Maxima. Anda dapat melakukannya dengan awalan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

Variabel semacam ini dapat digunakan dalam ekspresi simbolik lain. Perhatikan bahwa pada
perintah berikut, ruas kanan dari &amp;= dievaluasi sebelum
penetapan nilai ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    
    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk evaluasi ekspresi dengan nilai variabel tertentu,
Anda dapat menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi
ekspresi secara numerik menggunakan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


Untuk mendapatkan kode LaTeX dari suatu ekspresi, Anda dapat menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi layaknya ekspresi numerik.


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, cara di atas tidak berfungsi karena Maxima tidak mendukungnya.
Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih rapi dari perintah at(...) milik
Maxima).


\>$&fx with x=1/2


Penetapan nilai ini juga dapat bersifat simbolik.


\>$&fx with x=1+t


Perintah solve menyelesaikan ekspresi simbolik terhadap suatu variabel di Maxima.
Hasilnya adalah vektor solusi.


\>$&solve(x^2+x=4,x)


Bandingkan dengan perintah numerik "solve" di Euler, yang memerlukan nilai
awal, dan secara opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simboliknya. Euler akan mengabaikan tulisan x= dan sebagainya. Jika Anda
tidak memerlukan hasil numerik untuk perhitungan lanjutan, Anda juga dapat membiarkan
Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


    [-3.23607,  1.23607]

Untuk mendapatkan satu solusi simbolik tertentu, gunakan "with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya adalah
vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


Ekspresi simbolik dapat memiliki penanda (flags), yang menunjukkan perlakuan khusus di
Maxima. Beberapa flag dapat digunakan juga sebagai perintah, sementara yang lain tidak. Flag
ditambahkan dengan tanda "|" (bentuk yang lebih rapi dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan

\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan

\>$&factor(%)


# Fungsi (Functions)

Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi dapat berupa
fungsi satu baris (one-line) atau fungsi multi-baris (multiline).


Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi numerik satu baris
didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kami tampilkan semua kemungkinan definisi fungsi satu baris. Sebuah
fungsi dapat dievaluasi layaknya fungsi bawaan Euler.


\>f(2)


    4.472135955

Fungsi ini juga bekerja untuk vektor, mengikuti aturan bahasa matriks pada
Euler, karena ekspresi yang digunakan di dalam fungsi telah tervektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat diplot (digambar grafiknya). Alih-alih menuliskan ekspresi, kita hanya perlu memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
diberikan dalam bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus menambahkan
kata kunci "overwrite". Menimpa fungsi bawaan sangat berbahaya dan dapat
menimbulkan masalah bagi fungsi lain yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaan dengan awalan "_...", jika fungsi tersebut berada di
inti (core) Euler.


\>function overwrite sin (x) := \_sin(xÂ°) // mendefinisikan ulang sinus dalam derajat

\>sin(45)


    Variable xÂ not found!
    Use global or local variables defined in function sin.
    Error in degree
    Try "trace errors" to inspect local variables after errors.
    sin:
        useglobal; return _sin(xÂ°)  
    Error in:
    sin(45) ...
           ^

Sebaiknya kita hapus pendefinisian ulang sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Bawaan (Default Parameters)

Fungsi numerik dapat memiliki parameter bawaan (default).


\>function f(x,a=1) := a\*x^2


Mengabaikan parameter ini akan membuat fungsi menggunakan nilai bawaannya.


\>f(4)


    16

Menetapkan nilainya akan menimpa nilai bawaan tersebut.


\>f(4,5)


    80

Parameter yang ditetapkan (assigned parameter) juga menimpanya. Cara ini digunakan oleh banyak fungsi Euler
seperti plot2d, plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan merupakan parameter, variabel tersebut harus bersifat global. Fungsi satu baris dapat
membaca variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun parameter yang ditetapkan akan menimpa nilai global tersebut.


Jika argumen tidak ada dalam daftar parameter yang telah didefinisikan sebelumnya, argumen tersebut harus
dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler maupun
Maxima, dan bekerja di kedua lingkungan tersebut. Ekspresi pendefinisiannya dijalankan melalui
Maxima terlebih dahulu sebelum didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


Fungsi simbolik juga dapat digunakan dalam ekspresi numerik. Tentu saja, ini hanya akan
berhasil jika EMT dapat menafsirkan semua bagian di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi ini dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


\>solve(&g(x),0.5)


    0.703467422498

Cara berikut juga berhasil, karena Euler menggunakan ekspresi simbolik di dalam
fungsi g jika tidak menemukan variabel simbolik g, dan jika memang terdapat
fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)

\>$&P(x,4), $&expand(%)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)

\>function f(x) &= x^3-x; $&f(x)


Dengan &amp;= fungsi bersifat simbolik, dan dapat digunakan dalam ekspresi simbolik
lainnya.


\>$&integrate(f(x),x)


Dengan := fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi tersebut dengan kata kunci "map", fungsi dapat digunakan untuk vektor
x. Secara internal, fungsi dipanggil satu kali untuk semua nilai x, dan
hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai bawaan untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, dimungkinkan pula untuk menggunakan parameter yang ditetapkan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk elemen-elemen
individual di tempat lain. Hal ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


Fungsi simbolik semacam ini dapat digunakan untuk variabel-variabel simbolik.


Namun fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat pula fungsi simbolik murni, yang tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


Namun tentu saja, fungsi tersebut dapat digunakan dalam ekspresi simbolik atau dalam pendefinisian
fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


Sebagai ringkasan:


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi simbolik murni.


# Menyelesaikan Ekspresi (Solving Expressions)

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana satu variabel, kita dapat menggunakan fungsi solve().
Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara internal,
solve() menggunakan metode sekan (secant method).


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)

\>$&solve(x^2-2,x)

\>$&solve(a\*x^2+b\*x+c=0,x)

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


\>px &= 4\*x^8+x^7-x^4-x; $&px


Sekarang kita cari titik di mana nilai polinomial tersebut adalah 2. Pada solve(), nilai target
bawaan y=0 dapat diubah dengan variabel yang ditetapkan.


Kita gunakan y=2 dan periksa dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi.
Kita gunakan pemecah masalah simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


Cara termudah untuk mendapatkan nilai numeriknya adalah dengan mengevaluasi solusi tersebut
secara numerik layaknya sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara termudah adalah dengan
"with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor
persamaan dan pemecah simbolik solve(). Jawabannya berupa daftar dari daftar
persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


Fungsi f() dapat membaca variabel global. Namun sering kali kita ingin menggunakan
parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke f() adalah menggunakan daftar (list) berisi
nama fungsi dan parameternya (cara lainnya adalah menggunakan parameter titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berlaku untuk ekspresi. Namun, elemen daftar yang dinamai harus
digunakan. (Selengkapnya mengenai daftar ada di tutorial tentang sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0

\>$&fourier\_elim([x # 6],[x])

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R

\>$&fourier\_elim([x^3 - 1 \> 0],[x])

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])

\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


# Bahasa Matriks (The Matrix Language)

Dokumentasi inti EMT memuat pembahasan terperinci mengenai
bahasa matriks pada Euler.


Vektor dan matriks dimasukkan dengan tanda kurung siku, elemen dipisahkan dengan
koma, dan baris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dilambangkan dengan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //invers A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

# Uraian Materi Tambahan: Aljabar dan Eksponen

1. Sifat-Sifat Eksponen (Bilangan Berpangkat)
Eksponen menyatakan perkalian berulang dari suatu bilangan basis. Jika a adalah bilangan real 
dan m, n adalah bilangan bulat, berlaku sifat-sifat berikut:
- Perkalian basis sama: a^m \cdot a^n = a^{m+n}
- Pembagian basis sama: \frac{a^m}{a^n} = a^{m-n} (untuk a \neq 0)
- Pangkat dari bilangan berpangkat: (a^m)^n = a^{m \cdot n}
- Pangkat nol dan negatif: a^0 = 1 dan a^{-n} = \frac{1}{a^n} (untuk a \neq 0)


2. Identitas dan Perkalian Bentuk Aljabar
Perkalian suku-suku aljabar menggunakan sifat distributif. Beberapa bentuk khusus meliputi:
- Kuadrat Jumlah: (A + B)^2 = A^2 + 2AB + B^2
- Kuadrat Selisih: (A - B)^2 = A^2 - 2AB + B^2
- Selisih Dua Kuadrat: (A + B)(A - B) = A^2 - B^2


# Contoh Penyelesaian Masalah Menggambar Kurva/Grafik Fungsi di EMT

Contoh 1: Grafik Fungsi Kuadrat (Hasil Perkalian Polinomial)


\>plot2d("(x+6)\*(x+3)", a=-10, b=2, color=blue, thickness=2, title="Grafik Fungsi f(x) = x^2 + 9x + 18");


Penjelasan: Kurva berbentuk parabola terbuka ke atas karena koefisien utama x^2 positif.
Grafik memotong sumbu-x di x = -6 dan x = -3, serta memotong sumbu-y di (0, 18).


Contoh 2: Grafik Fungsi Eksponen


\>plot2d("2^x", a=-3, b=3, c=0, d=10, color=red, thickness=2, title="Grafik Fungsi Eksponen f(x) = 2^x");


Penjelasan: Kurva menunjukkan pertumbuhan eksponensial yang monoton
naik dari kiri ke kanan, melalui titik (0, 1) dan mendekati sumbu-x
sebagai asimtot datar.


# Contoh Penyelesaian Soal-Soal Aljabar (Minimal 5 Soal)

Soal 1 (Nomor 23): Jabarkan bentuk aljabar berikut. 


\>&expand((2\*a+3)\*(a+5))


    
                                  2
                               2 a  + 13 a + 15
    

Penjelasan: Perintah expand menjabarkan perkalian dua suku binomial
menggunakan hukum distributif, menghasilkan bentuk kuadrat 2a^2 + 13a
+ 15.


Soal 2 (Nomor 27): Tentukan hasil penjabaran dari kuadrat suku dua
berikut.


\>&expand((x+3)^2)


    
                                  2
                                 x  + 6 x + 9
    

Penjelasan: Menerapkan rumus kuadrat jumlah (A+B)^2 = A^2 + 2AB + B^2,
menghasilkan x^2 + 6x + 9.


Soal 3 (Nomor 37): Sederhanakan bentuk perkalian istimewa selisih dua
kuadrat berikut. 


\>SS&expand((n+6)\*(n-6))


    Variable SS not found!
    Error in:
    SS&amp;expand((n+6)*(n-6)) ...
      ^

Penjelasan: Menerapkan identitas selisih dua kuadrat (A+B)(A-B) = A^2
- B^2, menghasilkan n^2 - 36.


Soal 4 (Nomor 49): Sederhanakan dan ubah ke pangkat positif. 


\>&ratsimp(((24\*a^10\*b^(-8)\*c^7)/(12\*a^6\*b^(-3)\*c^5))^(-5))


    
                                      25
                                     b
                                  ----------
                                      20  10
                                  32 a   c
    

Penjelasan: Fungsi ratsimp menyederhanakan bagian dalam kurung
terlebih dahulu, lalu menerapkan pangkat luar negatif untuk
menghasilkan bentuk akhir dengan pangkat positif
\frac{b^{25}}{32a^{20}c^{10}}.


Soal 5 (Nomor 90): Hitung nilai dari operasi bilangan berpangkat
berikut. 


\>2^6 \* 2^(-3) / 2^10 / 2^(-8)


    2

\>function f(x)


    endfunction
</pre>
Penjelasan: EMT menghitung operasi eksponen dengan basis yang sama menggunakan sifat penjumlahan 
dan pengurangan pangkat (6 - 3 - 10 - (-8) = 1), yang menghasilkan nilai numerik 2.


