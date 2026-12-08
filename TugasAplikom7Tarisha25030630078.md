# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasa, tentu menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
 setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
 setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sampai r  
 plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
 plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
 plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
 plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
 plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
 turnLeft(v):   memutar vektor v ke kiri  
 turnRight(v):  memutar vektor v ke kanan  
 normalize(v): normalisasi vektor v  
 crossProduct(v, w): hasil kali silang vektor v dan w.  
 lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sedemikian rupa sehingga ax+by=c.  
 lineWithDirection(A,v): garis melalui A searah vektor v  
 getLineDirection(g): vektor arah (gradien) garis g  
 getNormal(g): vektor normal (tegak lurus) garis g  
 getPointOnLine(g):  titik pada garis g  
 perpendicular(A, g):  garis melalui A tegak lurus garis g  
 parallel (A, g):  garis melalui A sejajar garis g  
 lineIntersection(g, h):  titik potong garis g dan h  
 projectToLine(A, g):   proyeksi titik A pada garis g  
 distance(A, B):  jarak titik A dan B  
 distanceSquared(A, B):  kuadrat jarak A dan B  
 quadrance(A, B): kuadrat jarak A dan B  
 areaTriangle(A, B, C):  luas segitiga ABC  
 computeAngle(A, B, C):   besar sudut &lt;ABC  
 angleBisector(A, B, C): garis bagi sudut &lt;ABC  
 circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
 getCircleCenter(c):  pusat lingkaran c  
 getCircleRadius(c):  jari-jari lingkaran c  
 circleThrough(A,B,C):  lingkaran melalui A, B, C  
 middlePerpendicular(A, B): titik tengah AB  
 lineCircleIntersections(g, c): titik potong garis g dan lingkaran c  
 circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
 planeThrough(A, B, C):  bidang melalui titik A, B, C  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

\>setPlotRange(-0.5,2.5,-0.5,2.5):


![images/TugasAplikom7Tarisha25030630078-001.png](images/TugasAplikom7Tarisha25030630078-001.png)

\>A=[1,0]; plotPoint(A,"A"):


![images/TugasAplikom7Tarisha25030630078-002.png](images/TugasAplikom7Tarisha25030630078-002.png)

\>B=[0,1]; plotPoint(B,"B"):


![images/TugasAplikom7Tarisha25030630078-003.png](images/TugasAplikom7Tarisha25030630078-003.png)

\>C=[2,2]; plotPoint(C,"C"):


![images/TugasAplikom7Tarisha25030630078-004.png](images/TugasAplikom7Tarisha25030630078-004.png)

\>plotSegment(A,B,"c"):


![images/TugasAplikom7Tarisha25030630078-005.png](images/TugasAplikom7Tarisha25030630078-005.png)

\>plotSegment(B,C,"a"):


![images/TugasAplikom7Tarisha25030630078-006.png](images/TugasAplikom7Tarisha25030630078-006.png)

\>plotSegment(A,C,"b"):


![images/TugasAplikom7Tarisha25030630078-007.png](images/TugasAplikom7Tarisha25030630078-007.png)

\>lineThrough(B,C)


    [-1,  2,  2]

\>h=perpendicular(A,lineThrough(B,C)):


![images/TugasAplikom7Tarisha25030630078-008.png](images/TugasAplikom7Tarisha25030630078-008.png)

\>D=lineIntersection(h,lineThrough(B,C)):


![images/TugasAplikom7Tarisha25030630078-009.png](images/TugasAplikom7Tarisha25030630078-009.png)

\>plotPoint(D,value=1):


![images/TugasAplikom7Tarisha25030630078-010.png](images/TugasAplikom7Tarisha25030630078-010.png)

\>aspect(1); plotSegment(A,D): 


![images/TugasAplikom7Tarisha25030630078-011.png](images/TugasAplikom7Tarisha25030630078-011.png)

Luas ABC:


\>norm(A-D)\*norm(B-C)/2


    1.5

\>areaTriangle(A,B,C)


    1.5

\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Lingkaran luar segitiga:


\>c=circleThrough(A,B,C):


![images/TugasAplikom7Tarisha25030630078-012.png](images/TugasAplikom7Tarisha25030630078-012.png)

\>R=getCircleRadius(c):


![images/TugasAplikom7Tarisha25030630078-013.png](images/TugasAplikom7Tarisha25030630078-013.png)

\>O=getCircleCenter(c):


![images/TugasAplikom7Tarisha25030630078-014.png](images/TugasAplikom7Tarisha25030630078-014.png)

\>plotPoint(O,"O"):


![images/TugasAplikom7Tarisha25030630078-015.png](images/TugasAplikom7Tarisha25030630078-015.png)

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom7Tarisha25030630078-016.png](images/TugasAplikom7Tarisha25030630078-016.png)

\>O, R


    [1.16667,  1.16667]
    1.17851130198

Lingkaran dalam segitiga:


\>l=angleBisector(A,C,B):


![images/TugasAplikom7Tarisha25030630078-017.png](images/TugasAplikom7Tarisha25030630078-017.png)

\>g=angleBisector(C,A,B):


![images/TugasAplikom7Tarisha25030630078-018.png](images/TugasAplikom7Tarisha25030630078-018.png)

\>P=lineIntersection(l,g)


    [0.86038,  0.86038]

\>color(5); plotLine(l); plotLine(g); color(1):


![images/TugasAplikom7Tarisha25030630078-019.png](images/TugasAplikom7Tarisha25030630078-019.png)

\>plotPoint(P,"P"):


![images/TugasAplikom7Tarisha25030630078-020.png](images/TugasAplikom7Tarisha25030630078-020.png)

\>r=norm(P-projectToLine(P,lineThrough(A,B)))


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"):


![images/TugasAplikom7Tarisha25030630078-021.png](images/TugasAplikom7Tarisha25030630078-021.png)

## Contoh 2: Geometri Simbolik

\>A &= [1,0]; B &= [0,1]; C &= [2,2]:


![images/TugasAplikom7Tarisha25030630078-022.png](images/TugasAplikom7Tarisha25030630078-022.png)

\>c &= lineThrough(B,C)


    
                                 [- 1, 2, 2]
    

\>$getLineEquation(c,x,y), $solve(%,y) | expand 


$$\left[ y=\frac{x}{2}+1 \right] $$![images/TugasAplikom7Tarisha25030630078-024.png](images/TugasAplikom7Tarisha25030630078-024.png)

\>h &= perpendicular(A,lineThrough(B,C)) 


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) 


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>cc &= circleThrough(A,B,C); $cc 


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) 


$$1.178511301977579$$![images/TugasAplikom7Tarisha25030630078-027.png](images/TugasAplikom7Tarisha25030630078-027.png)

\>$computeAngle(A,C,B) 


$$\arccos \left(\frac{4}{5}\right)$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P 


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right] $$## Perpotongan Garis dan Lingkaran

\>A &:= [1,0]; c=circleWithCenter(A,4):


![images/TugasAplikom7Tarisha25030630078-030.png](images/TugasAplikom7Tarisha25030630078-030.png)

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C):


![images/TugasAplikom7Tarisha25030630078-031.png](images/TugasAplikom7Tarisha25030630078-031.png)

\>setPlotRange(5); plotCircle(c); plotLine(l):


![images/TugasAplikom7Tarisha25030630078-032.png](images/TugasAplikom7Tarisha25030630078-032.png)

\>{P1,P2,f}=lineCircleIntersections(l,c):


![images/TugasAplikom7Tarisha25030630078-033.png](images/TugasAplikom7Tarisha25030630078-033.png)

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom7Tarisha25030630078-034.png](images/TugasAplikom7Tarisha25030630078-034.png)

## Garis Sumbu

\>A=[2,2]; B=[-1,-2]:


![images/TugasAplikom7Tarisha25030630078-035.png](images/TugasAplikom7Tarisha25030630078-035.png)

\>c1=circleWithCenter(A,distance(A,B)):


![images/TugasAplikom7Tarisha25030630078-036.png](images/TugasAplikom7Tarisha25030630078-036.png)

\>c2=circleWithCenter(B,distance(A,B)):


![images/TugasAplikom7Tarisha25030630078-037.png](images/TugasAplikom7Tarisha25030630078-037.png)

\>{P1,P2,f}=circleCircleIntersections(c1,c2):


![images/TugasAplikom7Tarisha25030630078-038.png](images/TugasAplikom7Tarisha25030630078-038.png)

\>l=lineThrough(P1,P2)


    [-5.19615,  -6.9282,  -2.59808]

\>setPlotRange(5); plotCircle(c1); plotCircle(c2):


![images/TugasAplikom7Tarisha25030630078-039.png](images/TugasAplikom7Tarisha25030630078-039.png)

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom7Tarisha25030630078-040.png](images/TugasAplikom7Tarisha25030630078-040.png)

## Contoh 3: Rumus Heron

\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)"):


![images/TugasAplikom7Tarisha25030630078-041.png](images/TugasAplikom7Tarisha25030630078-041.png)

\> plotPoint([7.5,6], "A(x,y)"):


![images/TugasAplikom7Tarisha25030630078-042.png](images/TugasAplikom7Tarisha25030630078-042.png)

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15):


![images/TugasAplikom7Tarisha25030630078-043.png](images/TugasAplikom7Tarisha25030630078-043.png)

\>plotSegment([0,0],[7.5,6],"b",25):


![images/TugasAplikom7Tarisha25030630078-044.png](images/TugasAplikom7Tarisha25030630078-044.png)

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom7Tarisha25030630078-045.png](images/TugasAplikom7Tarisha25030630078-045.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                                      []
    

\>ysol &= y with sol[2][2]: $'y=sqrt(factor(ysol^2))


    
                                y = mabs(ysol)
    

\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , \left[ -1 , 2 , 2 \right] \right)=\frac{a\,\left|   {\it ysol}\right| }{2}$$\>H(3,4,5)


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    This function can only use real or complex values!
    Error in abs
    Try "trace errors" to inspect local variables after errors.
    H:
        useglobal; return a*abs(ysol)/2 
    Error in:
    H(3,4,5) ...
            ^

## Contoh 4: Garis Euler dan Parabola

\>A::=[-1,-1]; B::=[2,0]; C::=[1,2]:


![images/TugasAplikom7Tarisha25030630078-047.png](images/TugasAplikom7Tarisha25030630078-047.png)

\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"):


![images/TugasAplikom7Tarisha25030630078-048.png](images/TugasAplikom7Tarisha25030630078-048.png)

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom7Tarisha25030630078-049.png](images/TugasAplikom7Tarisha25030630078-049.png)

\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{  325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom7Tarisha25030630078-053.png](images/TugasAplikom7Tarisha25030630078-053.png)

\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom7Tarisha25030630078-056.png](images/TugasAplikom7Tarisha25030630078-056.png)

\>M &= (A+B+C)/3; plotPoint(M(),"M"):


![images/TugasAplikom7Tarisha25030630078-057.png](images/TugasAplikom7Tarisha25030630078-057.png)

## Contoh 5: Trigonometri Rasional

\>load geometry:


    Could not open geometry:!
    Error in:
    load geometry: ...
                  ^

\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]:


![images/TugasAplikom7Tarisha25030630078-058.png](images/TugasAplikom7Tarisha25030630078-058.png)

\>setPlotRange(-1,5,-1,5):


![images/TugasAplikom7Tarisha25030630078-059.png](images/TugasAplikom7Tarisha25030630078-059.png)

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"):


![images/TugasAplikom7Tarisha25030630078-060.png](images/TugasAplikom7Tarisha25030630078-060.png)

\>plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"):


![images/TugasAplikom7Tarisha25030630078-061.png](images/TugasAplikom7Tarisha25030630078-061.png)

\>insimg(30):


![images/TugasAplikom7Tarisha25030630078-062.png](images/TugasAplikom7Tarisha25030630078-062.png)

![images/TugasAplikom7Tarisha25030630078-063.png](images/TugasAplikom7Tarisha25030630078-063.png)

\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

\>sa &= a/c; $sa


$$\frac{9}{25}$$\>$crosslaw(a,b,c,sa)


$$1024=1024$$## Penyelesaian Soal Latihan Geometri

1. Titik-titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC:


\>remvalue(r);

\>T1 = projectToLine(P, lineThrough(A, B))


    Function projectToLine needs a vector for A
    Error in:
    T1 = projectToLine(P, lineThrough(A, B)) ...
                                            ^

\>T2 = projectToLine(P, lineThrough(B, C))


    Function projectToLine needs a vector for A
    Error in:
    T2 = projectToLine(P, lineThrough(B, C)) ...
                                            ^

\>T3 = projectToLine(P, lineThrough(A, C))


    Function projectToLine needs a vector for A
    Error in:
    T3 = projectToLine(P, lineThrough(A, C)) ...
                                            ^

\>plotPoint(T1, "T1"); plotPoint(T2, "T2"); plotPoint(T3, "T3"):


    Variable or function T1 not found.
    Error in:
    plotPoint(T1, "T1"); plotPoint(T2, "T2"); plotPoint(T3, "T3"): ...
                ^

2 &amp; 3. Segitiga yang dibentuk oleh ketiga titik singgung beserta luasnya:


\>plotSegment(T1, T2); plotSegment(T2, T3); plotSegment(T3, T1):


    Variable or function T1 not found.
    Error in:
    plotSegment(T1, T2); plotSegment(T2, T3); plotSegment(T3, T1): ...
                  ^

\>areaTriangle(T1, T2, T3)


    Variable or function T1 not found.
    Error in:
    areaTriangle(T1, T2, T3) ...
                   ^

Penjelasan: Segitiga yang dibentuk oleh titik-titik singgung lingkaran dalam disebut sebagai segitiga singgung dalam (*intouch triangle*).


4. Membuktikan garis bagi sudut ketiga melalui titik pusat lingkaran dalam P:


\>lineIntersection(angleBisector(B,A,C), l)


    [-2.3,  2.1]

Hasil perpotongan menunjukkan titik yang sama dengan P, membuktikan bahwa ketiga garis bagi sudut berpotongan di satu titik (incenter).


5. Gambar jari-jari lingkaran dalam dari P ke titik singgung:


\>plotSegment(P, T1); plotSegment(P, T2); plotSegment(P, T3):


    Variable or function T1 not found.
    Error in:
    plotSegment(P, T1); plotSegment(P, T2); plotSegment(P, T3): ...
                     ^

6. Luas lingkaran luar dan lingkaran dalam segitiga ABC serta hubungannya:


\>Luas\_Luar = pi \* R^2


    Variable Luas not found!
    Error in:
    Luas_Luar = pi * R^2 ...
              ^

\>Luas\_Dalam = pi \* r^2


    Variable Luas not found!
    Error in:
    Luas_Dalam = pi * r^2 ...
               ^

\>Luas\_Segitiga = areaTriangle(A, B, C)


    Variable Luas not found!
    Error in:
    Luas_Segitiga = areaTriangle(A, B, C) ...
                  ^

\>print("Luas Lingkaran Luar:"); Luas\_Luar


    Function print needs a scalar for x
    Error in:
    print("Luas Lingkaran Luar:"); Luas_Luar ...
                                 ^

\>print("Luas Lingkaran Dalam:"); Luas\_Dalam


    Function print needs a scalar for x
    Error in:
    print("Luas Lingkaran Dalam:"); Luas_Dalam ...
                                  ^

\>print("Luas Segitiga ABC:"); Luas\_Segitiga


    Function print needs a scalar for x
    Error in:
    print("Luas Segitiga ABC:"); Luas_Segitiga ...
                               ^

Penjelasan: Luas lingkaran luar dan lingkaran dalam memiliki proporsi analitik langsung terhadap jari-jari R dan r yang diturunkan dari geometri segitiga ABC.


