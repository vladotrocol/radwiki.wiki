    #--------Materiale--------
    # Material de plastic alb   
        void plastic alb
        0
        0
        5  1 1 1  0.1  0.8

    # Material de plastic rosu   
        void plastic rosu
        0
        0
        5  .6  .1  .1  0.1 0.2

    # Material de plastic verde
        void plastic verde
        0
        0
        5  0  1  0  0  0

    # Material sursa lumina
        void light lumina_alba
        0
        0
        3 200 200 200  

    # Material sticla
        void dielectric sticla
        0
        0
        5  .5  .5  .5  1.5  0

    #---------Lumini------------
    # Sursa de lumina
        lumina_alba sphere sursa_lumina
        0
        0
        4  3  -3  -8  .125

    #--------Geometrie----------
    # Suprafata de sprijin
        alb polygon plan
        0
        0
        12
            -5  5 0
             5  5 0
             5 -5 0
            -5 -5 0

    # Sfera de sticla
        sticla sphere sfera_mea1
        0
        0
        4  0  0  -1  .5

    # Sfera de plastic verde
        verde sphere sfera_mea2
        0
        0
        4  -1  0  -1  .5

    # Sfera de plastic rosu
        rosu sphere sfera_mea3
        0
        0
        4  1  0  -1  .5