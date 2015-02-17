## Continut

### Descriere Generala

Radiance e un raytracer gratuit si open-source care foloseste metoda _Backtracing_. Aceasta presupune setarea unui punct de referinta (aka viewpoint) de la care se reconstruieste drumul razelor catre sursele de lumina.

Inputul pentru Radiance presupune o lista de obiecte geometrice, materiale si surse de lumina.

Proprietatile acestora sunt descrise intr-un fisier scena.

La randarea scenei finale e nevoie si de setarile camerei (pozitie, direction) impreuna cu o serie de setari optionale.

### Scena

Scena este descrisa intr-un fisier de tip `.rad` .
Aici sunt enumerate pe rand toate sursele de lumina, materialele si obiectele geometrice.
Ordinea conteaza deoarece materialele trebuie definite inainte de a fi invocat.
Un material e invocat in descrierea surselor de lumina sau a obiectelor geometrice.

### Materialele

Radiance are o serie de shadere predefinite descrise [aici](http://radsite.lbl.gov/radiance/refer/ray.html#Materials)

Sa luam ca exemplu materialul `plastic`

    mod plastic id
    0
    0
    5 red green blue spec rough

### Pipeline

* 