=====================================================================
  DEAD OF NIGHT: DARK ASCENT
  Juego 3D de escape y terror
=====================================================================

Universidad Continental - Ingenieria de Sistemas
Curso: Desarrollo de Videojuegos / Programacion Grafica
Autores: Marializ Velasquez Quispe
         Jeferson Santiago Alvarado Mamani
Version de entrega: U3-Hito3-Final
Nombre del proyecto en Unity: BosqueEsqueletos


---------------------------------------------------------------------
1. DE QUE TRATA
---------------------------------------------------------------------
Una joven cruza de noche un bosque maldito. Si se acerca demasiado,
los esqueletos salen de la tierra y la persiguen. Tiene 3 vidas para
llegar a la meta y escapar.


---------------------------------------------------------------------
2. COMO JUGARLO EN EL NAVEGADOR (la forma mas facil)
---------------------------------------------------------------------
Opcion A: Abrir el enlace del juego
   https://jefricms.itch.io/dead-of-nigth-dark-ascent
   Abrelo en Chrome, Edge o Firefox. La primera vez tarda unos
   segundos en cargar.

Opcion B: Usar el archivo .zip de la version web
   1) Descomprime el .zip en una carpeta.
   2) IMPORTANTE: no abras index.html con doble clic. El navegador
      lo bloquea y se queda en pantalla negra o cargando.
   3) Abre una ventana de comandos (CMD o PowerShell) DENTRO de la
      carpeta descomprimida y escribe:

         python -m http.server 8000

      (Necesitas tener Python instalado: https://www.python.org)
   4) Abre el navegador y entra a:

         http://localhost:8000

   5) Para cerrar el servidor, vuelve a la ventana de comandos y
      pulsa Ctrl + C.


---------------------------------------------------------------------
3. COMO ABRIR EL PROYECTO EN UNITY (para revisarlo o editarlo)
---------------------------------------------------------------------
Que necesitas:
   - Unity Hub (https://unity.com/download)
   - Unity 6, version 6000.6.0f1 (la misma del proyecto)
   - Git o GitHub Desktop, si lo vas a bajar de GitHub

Pasos:
   1) Baja el proyecto desde GitHub:
      Repositorio: https://github.com/Jefricms/BosqueEsqueletos.git
      Con GitHub Desktop: File > Clone repository.
      O descarga el .zip del repositorio y descomprimelo.
   2) Abre Unity Hub y pulsa "Add" > "Add project from disk".
   3) Elige la carpeta del proyecto (la que tiene dentro las
      carpetas Assets, Packages y ProjectSettings).
   4) Abre el proyecto con Unity 6000.6.0f1.
   5) Espera. La primera vez tarda varios minutos porque Unity
      prepara todo. Es normal.
   6) Si aparece una ventana de "TMP Importer", pulsa
      "Import TMP Essentials".
   7) En la ventana Project, abre:
         Assets > Scenes > MenuPrincipal
   8) Pulsa el boton Play (el triangulo de arriba al centro).

Si Unity te pide cambiar de version o actualizar paquetes, acepta
solo si es la misma version 6 de Unity.


---------------------------------------------------------------------
4. CONTROLES
---------------------------------------------------------------------
   Clic izquierdo ............ caminar hasta ese punto del suelo
   Shift + clic izquierdo .... correr hasta ese punto
   Clic derecho + mouse ...... girar la camara
   Rueda del mouse ........... acercar o alejar la camara
   V ......................... cambiar entre primera y tercera persona
   H ......................... ocultar o mostrar los controles
   R ......................... reintentar (al terminar la partida)
   M ......................... volver al menu (al terminar la partida)

El personaje se mueve solo con el mouse. Las teclas WASD no lo mueven.


---------------------------------------------------------------------
5. COMO SE GANA Y COMO SE PIERDE
---------------------------------------------------------------------
   - Tienes 3 vidas (los circulos rojos de arriba a la derecha).
   - Al entrar a la zona del bosque salen 4 esqueletos de la tierra.
   - Si te ven (a menos de 10 metros), te persiguen. Si logras
     alejarte (15 metros), te pierden.
   - Cada golpe te quita 1 vida y te protege unos 3 segundos.
   - Ganas si llegas a la meta, al otro lado del bosque.
   - Pierdes si te quedas sin vidas.


---------------------------------------------------------------------
6. COMO CREAR LA VERSION WEB DESDE UNITY
---------------------------------------------------------------------
   1) File > Build Profiles.
   2) Elige la plataforma "Web" y pulsa "Switch Platform".
   3) En la lista de escenas (Scene List) deben estar, en este orden:
         0 - MenuPrincipal
         1 - Juego
      (Con cada escena abierta, pulsa "Add Open Scenes").
   4) Pulsa "Build" y elige una carpeta vacia.
   5) Comprime la carpeta resultante en un .zip.
   6) Si el .zip pesa mas de 10 MB, subelo a itch.io (tipo de
      proyecto HTML, marcando que se juega en el navegador) y
      pon el enlace en el texto de entrega.


---------------------------------------------------------------------
7. ORGANIZACION DEL PROYECTO
---------------------------------------------------------------------
   Assets/Scenes ...... MenuPrincipal y Juego
   Assets/Scripts ..... programas del juego (movimiento, camara,
                        esqueletos, vidas, menu)
   Assets/Shaders ..... efectos visuales propios (aparicion de los
                        esqueletos y luz de los muros)
   Assets/Prefabs ..... esqueleto, pino y personaje
   Assets/Models ...... modelos y animaciones
   Assets/imagen ...... imagen del menu principal


---------------------------------------------------------------------
8. PROBLEMAS FRECUENTES
---------------------------------------------------------------------
   * Pantalla negra o "cargando" en el navegador:
        No abras index.html con doble clic. Usa el paso 2, opcion B.

   * El boton JUGAR da error de escena no encontrada:
        En File > Build Profiles agrega MenuPrincipal y Juego
        (paso 6).

   * Los esqueletos no se mueven:
        Selecciona el Terrain, en el componente NavMesh Surface
        pulsa "Bake" para volver a dibujar el mapa de caminos.

   * Aparece un error rojo al abrir el proyecto:
        Revisa que estes usando Unity 6000.6.0f1 y que la ventana
        Console no muestre errores de scripts.

   * Los textos con tildes salen como cuadros:
        En Project busca "LiberationSans SDF" y cambia
        "Atlas Population Mode" a "Dynamic".


---------------------------------------------------------------------
9. CREDITOS Y RECURSOS
---------------------------------------------------------------------
   - Motor: Unity 6
   - Personajes y animaciones: Mixamo (https://www.mixamo.com)
   - Pinos: LPW_Tree_B1_9m_01 y paquete Nature Starter Kit 2
   - Musica y sonidos: [COMPLETAR: nombre y pagina de donde se bajaron]
   - Imagen del menu principal: [COMPLETAR: autor o herramienta]


---------------------------------------------------------------------
10. ENLACES DE LA ENTREGA
---------------------------------------------------------------------
   Juego (navegador): https://jefricms.itch.io/dead-of-nigth-dark-ascent
   Repositorio:       https://github.com/Jefricms/BosqueEsqueletos.git
   Etiqueta (tag):    U3-Hito3-Final
   Carpeta en Drive:  https://drive.google.com/drive/folders/1oGGXWsRLpyZC_cBtJ1Bk-ngJWVNPeqP5?usp=sharing

=====================================================================
