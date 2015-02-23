### Link-uri utile
* [Radiance Tutorial](http://radsite.lbl.gov/radiance/refer/tutorial.html)
* [Radiance Reference](http://radsite.lbl.gov/radiance/refer/ray.html)
* [Radiance wiki](http://www.bozzograo.net/radiancewiki/doku.php)
* [Documentatie OBJ](http://en.wikipedia.org/wiki/Wavefront_.obj_file)
* [Science behind Radiance](http://cg.informatik.uni-freiburg.de/course_notes/graphics_04_lighting.pdf)
* [Mailinglist: radiance pe textura](http://radsite.lbl.gov/radiance/digests_html/v2n9.html#ILLUMINATION_MAPS)
* [Mailinglist: radiance si materiale importate](http://www.radiance-online.org/pipermail/radiance-general/2010-May/006810.html)

### Lista de fisiere

* [.rad](https://github.com/vladotrocol/radwiki/wiki/Example-.rad-file)
* [.vf](https://github.com/vladotrocol/radwiki/wiki/Camera-File)
* [.obj](https://github.com/vladotrocol/radwiki/wiki/Example-OBJ)
* [.mtl](https://github.com/vladotrocol/radwiki/wiki/Example-mtl-file)
* [.rad (obj meta)](https://github.com/vladotrocol/radwiki/wiki/Exemplu-de-Obj-Meta)
* [.map](https://github.com/vladotrocol/radwiki/wiki/Exemplu-de-.map)

### Cuprins

* [Rezumat](https://github.com/vladotrocol/radwiki/wiki/Radiance#rezumat)
* [Descriere Generala](https://github.com/vladotrocol/radwiki/wiki/Radiance#descriere-generala)
* [Scena](https://github.com/vladotrocol/radwiki/wiki/Radiance#scena)
    * [Descriere Scena](https://github.com/vladotrocol/radwiki/wiki/Radiance#descriere-scena)
    * [Materiale](https://github.com/vladotrocol/radwiki/wiki/Radiance#materiale)
    * [Primitive](https://github.com/vladotrocol/radwiki/wiki/Radiance#primitive)
    * [Surse de lumina](https://github.com/vladotrocol/radwiki/wiki/Radiance#surse-de-lumina)
* [Pipeline pentru .rad generat manual](https://github.com/vladotrocol/radwiki/wiki/Radiance#pipeline-pentru-rad-generat-manual)
    * [Scena mea](https://github.com/vladotrocol/radwiki/wiki/Radiance#scena-mea)
    * [Octree](https://github.com/vladotrocol/radwiki/wiki/Radiance#octree)
    * [Preview](https://github.com/vladotrocol/radwiki/wiki/Radiance#preview)
    * [Camera](https://github.com/vladotrocol/radwiki/wiki/Radiance#camera)
    * [Randare](https://github.com/vladotrocol/radwiki/wiki/Radiance#randare)
    * [Conversie imagini](https://github.com/vladotrocol/radwiki/wiki/Radiance#conversie-imagini)
* [Import .obj](https://github.com/vladotrocol/radwiki/wiki/Radiance#import-obj)
    * [Structura .obj](https://github.com/vladotrocol/radwiki/wiki/Radiance#structura-obj)
    * [Modelul meu](https://github.com/vladotrocol/radwiki/wiki/Radiance#modelul-meu)
    * [Generare de date meta pentru obj](https://github.com/vladotrocol/radwiki/wiki/Radiance#generare-de-date-meta-pentru-obj)
    * [Convertirea in rad](https://github.com/vladotrocol/radwiki/wiki/Radiance#convertirea-in-rad)
    * [Maparea Materialelor](https://github.com/vladotrocol/radwiki/wiki/Radiance#maparea-materialelor)
* [Falsecolor](https://github.com/vladotrocol/radwiki/wiki/Radiance#falsecolor)
    * [Definitii](https://github.com/vladotrocol/radwiki/wiki/Radiance#definitii)
    * [Falsecolor.pl](https://github.com/vladotrocol/radwiki/wiki/Radiance#falsecolorpl)
        * [Input](https://github.com/vladotrocol/radwiki/wiki/Radiance#input)
        * [Parametrii](https://github.com/vladotrocol/radwiki/wiki/Radiance#parametrii)


### Rezumat

* Octree: `oconv test.rad > test.oct`
* Preview la rad: `rvu -vf test_view.vf -av .02 .02 .02 test.oct`
* Fisier camera: `rvu -vp 0 0 -5 -vd 0 0 1 -vu 0 1 0 -vh 54 -vv 54`
* Randare: `rpict -vf test_view.vf -av .02 .02 .02 test.oct > test.pic` 
* Bmp: `ra_bmp test.pic > test.bmp` 
* Obj2rad: `obj2rad test.obj > test.rad`
* Obj meta: `obj2rad -n test.obj > test_m.rad`   
* Obj2rad cu map:`obj2rad -m file.map test.obj > test.rad`
* Falsecolor cu 1 hdr: `perl falsecolor.pl −ip irrad.hdr > falsecolor.hdr`
* Falsecolor cu 2 hdr: `perl falsecolor.pl −i irrad.hdr −p rad.hdr > lux.hdr`
* Falsecolor cu 10 contururi, scara 200, magnitudine 20, logaritmica, unitate LUX:

`perl falsecolor.pl −i irrad.hdr −p rad.hdr -cl -n 10 -s 200 -m 20 -log 2 -l Lux > lux.hdr`

### Descriere Generala

* Radiance e un ray-tracer gratuit si open-source care foloseste metoda _Backwards ray-tracing_. Aceasta presupune setarea unui punct de referinta (a.k.a. view point) de la care se reconstruieste drumul razelor catre sursele de lumina.

* Inputul pentru Radiance presupune o lista de obiecte geometrice, materiale si surse de lumina.

* Proprietatile acestora sunt descrise intr-un fisier scena.

* La randarea scenei finale e nevoie si de setarile camerei (pozitie, direction) impreuna cu o serie de setari optionale.

### Scena

#### Descriere Scena

* Scena este descrisa intr-un fisier de tip `.rad` .
* Aici sunt enumerate pe rand toate sursele de lumina, materialele si obiectele geometrice.
* Ordinea conteaza deoarece materialele trebuie definite inainte de a fi invocat.
* Un material e invocat in descrierea surselor de lumina sau a obiectelor geometrice.

#### Materiale

* Radiance are o serie de shadere predefinite descrise [aici](http://radsite.lbl.gov/radiance/refer/ray.html#Materials)

Sa luam ca exemplu materialul `plastic`

    void plastic mat_name
    0
    0
    5 red green blue spec rough

* Variabelele pe care dorim sa le modificam sunt `mat_name` pentru a defini numele de referinta, `red green blue` pentru a defini culoarea `[0.0 - 1.0]` si `spec rough` pentru a seta specularitatea si asprimea (intervalele recomandate sunt `[0.0 - 0.1]` si `[0.0 -0.2]` )

Un material din plastic albastru inchis cu numele `plastic_albastru` ar arata asa:

    void plastic plastic_albastru
    0
    0
    5 .3 .3 .8 .05 .1

Un material pentru o sursa de lumina ar arata asa:

    void light bright
    0
    0
    3  100  100  100

#### Primitive

* O lista completa cu toate primitivele se gaseste [aici](http://radsite.lbl.gov/radiance/refer/ray.html#Surfaces)

Cu o sintaxa asemanatoare cu cea a materialelor putem defini o sfera:

     plastic_albastru sphere sfera_mea
     0
     0
     4  .7  1.125  .625  .125

* Putem defini materialul (`plastic_albastru`), numele obiectului (`sfera_mea`), coordonatele xyz ale centrului sferei (`.7 1.125 .625`) si raza (`.125`).

#### Surse de lumina

* Pana acum am descoperit doar un tip de sursa de lumina, mai exact un obiect geometric ce radiaza lumina. Aceasta proprietate speciala a geometriei este data de tipul diferit de shader (in cazul nostru `light`):

Un exemplu de sursa de lumina ar fi: 

     bright sphere sursa_lumina
     0
     0
     4  2  1  1.5  .125

* `bright` este numele materialului descris in sectiunea anterioara

### Pipeline pentru `.rad` generat manual

#### Scena mea

* Un exemplu de scena scrisa manual se gaseste [aici](https://github.com/vladotrocol/radwiki/wiki/Example-.rad-file)

#### Octree

* Pentru ca scena sa fie parcursa de ray-tracer intr-un mod cat mai eficient, fisierul rad este convertit intr-o structura de date de tip `octree` optimizata in acest scop.

* Pentru a converti `.rad` in `.oct` se foloseste urmatoarea comanda:
 
    * `oconv test.rad > test.oct` [docs](http://radsite.lbl.gov/radiance/man_html/oconv.1.html)

* Odata ce avem `test.oct` generat il putem folosi pentru a porni randarea efectiva.

#### Preview

* Pentru o previzualizare rapida folositi comanda `rvu`:

    * `rvu -vp -.4 -.4 -5 -vd 0 0 1 -vu 0 1 0 -vh 54 -vv 54 -av 0.02 0.02 0.02 test.oct` [docs](http://radsite.lbl.gov/radiance/man_html/rvu.1.html)

* De retinut e ca `rvu` trebuie folosit numai pentru vizualizare rapida si mai ales pentru pozitionarea camerei si nu pentru a genera imaginea finala.

#### Camera

* Am sa vorbesc acum un pic despre parametrii trimisi mai sus:

    * `-vp -.4 -.4 -5` si `-vd 0 0 1` reprezinta pozitia si directia in care camera priveste.
    * `-vu 0 1 0` seteaza ca axa y sa fie cea verticala ecranului.
    * `-vh 54`  si `-vv 54` reprezinta rezolutia pe orizontala si respectiv verticala
    * `-av .02 .02 .02` seteaza o lumina ambientala (RGB)
    * ![camera](http://i.imgur.com/dxxsQu4.png)

* Diverse camere sau view-uri pot fi salvate in fisiere `.vf` ce pot fi scrise manual:

    * `rvu -vp -.4 -.4 -5 -vd 0 0 1 -vu 0 1 0 -vh 54 -vv 54`

* Sau pot fi generate de GUI. 

    * Rulam comanda : `rvu -vp -.4 -.4 -5 -vd 0 0 1 -vu 0 1 0 -vh 54 -vv 54 -av 0.02 0.02 0.02 test.oct`
    * Repozitionam camera din GUI
    * In campul consola (unde bagi comenzi) : `view test_view.vf`

* Pentru a incarca un fiesier camera folosim flagul `-vf`, in exemplul nostru:
    
    * `rvu -vf test_view.vf -av .02 .02 .02 test.oct`
    * Camera aleasa de mine se gaseste [aici](https://github.com/vladotrocol/radwiki/wiki/Camera-File)

#### Randare

* Randarea propriu-zisa se face folosind comanda `rpict`:
    * `rpict -vf test_view.vf -av .02 .02 .02 test.oct > test.pic` [docs](http://radsite.lbl.gov/radiance/man_html/rpict.1.html)
    * `rpict` poate scoate output-ul intr-un fisier `.pic` sau `.hdr`
    * Atentie! nu rulati fara sa precizati fisierul de output

#### Conversie imagini
* Pentru a deschide imaginea cu usurinta o convertim intr-un `.bmp`:

    * `ra_bmp test.pic > test.bmp` [docs](http://radsite.lbl.gov/radiance/man_html/ra_bmp.1.html)

### Import `.obj`

#### Structura `.obj`

* La exportarea unei scene 3d se genereaza mai multe fisiere:
    * Descrierea geometriei in `.obj`
    * Descrierea materialelor in `.mtl`
    * Un folder ce contine texturile referentiate
* Fisierul `.obj` este structural astfel:
    * Comment cu date de provenienta
    * Importarea librariei de materiale
    * O enumerare de grupuri (`g`) si obiecte (`o`) in functie de cum a fost structurata scena
    * In fiecare grup o enumerare de poligoane descrise prin:
        * Material
        * Pozitia fiecarui vertex
        * Pozitia a vertexului UV pentru textura
        * Descriere a fetelor
    * Mai multe informatii [aici](http://en.wikipedia.org/wiki/Wavefront_.obj_file)

#### Modelul meu

* Gasiti un exemplu de obj [aici](https://github.com/vladotrocol/radwiki/wiki/Example-OBJ)
* Fisierul `.mtl` corespunzator [aici](https://github.com/vladotrocol/radwiki/wiki/Example-mtl-file)

#### Generare de date meta pentru `.obj`

* Executabilul `obj2rad` din pachetul radiance are rolul de a converti fisierele `.obj` in fisiere `.rad`
* Unul din parametrii, mai exact `-n`, are rolul de a crea un fisier meta care descrie structura obj-ului.
* Comanda executata este urmatoarea: `obj2rad -n test.obj > test_meta.rad`
* Informatiile din fisierul meta pot fi mai apoi folosita ca indrumator pentru a genera fisierul de mapare a materialelor.
* Exemplu de fisier meta generap pe obj-ul meu [aici](https://github.com/vladotrocol/radwiki/wiki/Exemplu-de-Obj-Meta)
 
#### Convertirea in `.rad`

* Convertirea unui `.obj` in `.rad` e foarte simpla:
    * `obj2rad test.obj > test.rad` [docs](http://radsite.lbl.gov/radiance/man_html/obj2rad.1.html)

#### Maparea materialelor

* Din cate am inteles nu exista un mod automat de a transfera materialele din `.obj` in `.rad`. Parerea mea e ca acest fisier `.map` e folosit ca premiu de consolare.
* Procesul e urmatorul:
    * Pentru fiecare grup sau obiect adauga la campul de material (din `.rad`) numele ales de mine pentru toate poligoanele ce apartin acestui grup sau obiect.
    * Pentru fiecare poligon care are materialul `x` in `.obj` inlocuieste campul materialului din poligonul respectiv din `.rad` cu materialul `y`.
    * In rest foloseste materialul `default`
* Comanda pentru folosirea fisierului `.map`:

    `obj2rad -m test_map.map test.obj > test.rad`

* Un exemplu simplu (ce nu merge cu fisirele folosite mai sus) gasiti [aici](https://github.com/vladotrocol/radwiki/wiki/Exemplu-de-.map)

* Si aici:

test.map:

      default ;
      white (Object "Cube");
      black (Object "Plane");
      glass (Material "Translucent_Glass_Blue")

* In traducere:

Toate poligoanele din obiectul `Plane` primesc materialul black:

`test.rad:`

        black polygon Plane.1
        0
        0
        12
             -6.083834                  0           6.083834
              6.083834                  0           6.083834
              6.083834                  0          -6.083834
             -6.083834                  0          -6.083834

.

Toate poligoanele din obiectul `Cube` primesc materialul `white`:

`test.rad:`

    white polygon Cube.2
    0
    0
    9
          -0.63092          -0.226328           0.592326
         -0.537873          -0.057997           1.154378
         -1.052088            -0.0646           0.954513

* Toate poligoanele ce in `.obj` aveau materialul `Translucent_Glass_Blue` primesc materialul `glass`
* Ce ramane primeste `default`

### Falsecolor

#### Definitii

* _**Falsecolor**_ = algoritmul care generaza un **luminance map** : [docs](http://radsite.lbl.gov/radiance/man_html/falsecolor.1.html)

* _**Luminance**_ = cantitatea de lumina care **parcurge** (trece prin), este **emisa** sau **reflectata** de scena : [docs](http://en.wikipedia.org/wiki/Luminance)

* _**Radiance**_ = cantitatea de lumina **emisa** de scena : [docs](http://en.wikipedia.org/wiki/Radiance)

* _**Irradiance**_ = cantitatea de lumina **primita** de scena : [docs](http://en.wikipedia.org/wiki/Irradiance)

#### `falsecolor.pl`

* `falsecolor.pl` e un script perl inclus in pachetul radiance si pentru a-l rula in command prompt trebuie instalat perl de [aici](http://padre.perlide.org/download.html) sau alte surse.

##### Input

* Inputul pentru falsecolor poate fi o imagine hdr in formatul standard `.hdr` sau un formatul specific motorului radiance `.pic` care contine informatia de radiance.

`perl falsecolor.pl −ip irrad.hdr > falsecolor.hdr` [docs](http://radsite.lbl.gov/radiance/man_html/falsecolor.1.html)

* De asemenea pot fi folosite doua imagini hdr una reprezentand scena randata ce contine valori de _radiance_ si una care contine valorile de _irradiance_. 

`perl falsecolor.pl −i irrad.hdr −p rad.hdr > lux.hdr`

##### Parametrii

* `-l Lux` = schimba **textul**(din cate inteleg eu) de la legenda din `cd/mp` in `Lux`
* `-log 2` =  schimba tipul de procesare a valorilor din _liniar_ in _logaritmic_
* `-s 200` = schimba scara de la 1 la 200
* `-m 20` = inmulteste valorile cu 20 (pentru a se potivi la scara) 
* `-cl` = in loct de luminance map se folosesc niste _contour lines_ 
* `-n` = schimba numarul de contururi