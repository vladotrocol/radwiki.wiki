Comenzi bat utile:

`@ECHO OFF` = fara output

`PAUSE` = consola nu se inchide dupa executare

`DEL` = sterge fisier

`MKDIR` = director now

`MOVE` = muta fisierul

`CD` = schimba directorul

Lux.bat:

    perl falsecolor.pl -ip in_scene.hdr -s 200 -m 200 -l Lux > out_scene_lux.hdr
    perl falsecolor.pl -ip in_scene.hdr -s 200 -m 200 -l Lux -cl -n 20 > out_scene_cl.hdr
    ra_bmp in_scene.hdr > out_scene.bmp
    ra_bmp out_scene_lux.hdr > out_scene_lux.bmp
    ra_bmp out_scene_cl.hdr > out_scene_cl.bmp

Clean.bat:

    del "*.mxi"
    mkdir out
    mkdir "out\bmp"
    mkdir "out\hdr"
    move "out_*.bmp" "out\bmp"
    move "out_*.hdr" "out\hdr"

* `clean.bat` : 

    * sterge toate fisierele `.mxi` din folder 
    * creeaza directoarele : `out`, `out\bmp`, `out\hdr` 
    * muta toate fisierele `.bmp` in `out\bmp`
    * muta toate fisierele `.hdr` in `out\hdr\`
