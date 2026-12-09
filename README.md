# La Princesa y los Marinos

Un juego de plataformas de un solo toque, hecho para la **Peña Los Marinos de Teruel**.
La princesa y su ayudante marinero tienen una misión: llegar a la Plaza del Torico y poner el pañuelico.

![La Princesa y los Marinos](juego/assets/mapa-1.jpg)

## Cómo se juega

- Al abrir el juego aparece la pantalla de **JUGAR**. Al tocarlo se ve la **intro con sonido** y, al terminar, la **selección de niveles**.
- La princesa corre sola. **Toca la pantalla para saltar**; **toca otra vez en el aire para el doble salto**.
- El marinero va detrás, con **dos tercios del tamaño** de la princesa, replicando los saltos.
- Recoge **100 caramelos por nivel** (estrellas, piruletas, chocolate y caramelos), repartidos por todo el nivel y **el doble de grandes** que antes.
- Los caramelos bajos se cogen con un salto normal. Los altos necesitan **doble salto**. **El 65% de los huecos son normales** (se pasan con un salto) y **el 35% son el doble de anchos** (solo se cruzan con doble salto); los dobles llevan el aviso **“SALTA 2 VECES”**. **Las calles de Teruel no tienen huecos.**
- **No hay límite de tiempo: el nivel termina al llegar a 100 puntos.** Cada **estrella vale 1 punto**, cada **caramelo 2** y cada **piruleta 3**.
- Si caes o chocas, **vuelves al último banderín que hayas pasado**, no al principio. No hay vidas ni “game over”.
- Hay **4 niveles** y **cada uno va un poco más rápido** que el anterior.
- Al terminar los 4 se desbloquea el **Modo Fiesta** infinito, con récord.

### Niveles

1. **El mundo de la princesa** — castillo de caramelo, arcoíris y nubes.
2. **Las calles de Teruel** — fondo ilustrado con el viaducto, los edificios y los árboles. **Sin agujeros en el suelo**: solo hay que esquivar **jamones** (un salto) y **dinosaurios** (doble salto), y hay **plataformas de madera** para subirse a coger estrellas altas.
3. **La charanga de los marinos** — fondo ilustrado con las torres mudéjares y el barco “Marinos”, con los niños de la charanga (tambor, trompeta y platillos) que se saltan con un salto y la pancarta de “Los Marinos” que necesita doble salto.
4. **La Plaza del Torico** — fondo ilustrado de la plaza: el torico sobre su columna, fachadas de colores y cielo con nubes. Hay **toros** que esquivar y **baldas dobles** (una encima de otra) para subir a coger estrellas.

El progreso, los caramelos y el récord se guardan en el propio navegador.

## Jugar en el ordenador

Abre `juego/index.html` con Chrome, Edge o Safari. No hay que instalar nada.

## Jugar en el móvil (misma Wi-Fi)

En el ordenador, desde la carpeta del proyecto:

```bash
python -m http.server 8080 --bind 0.0.0.0
```

Averigua la IP del ordenador con `ipconfig` (por ejemplo `192.168.1.50`) y abre en el móvil:

```
http://192.168.1.50:8080/juego/index.html
```

Si Windows pregunta por el cortafuegos, permite Python en la red privada.
El móvil y el ordenador tienen que estar en la misma Wi-Fi.

## Publicarlo para enviar un enlace

La carpeta **`juego/`** es autosuficiente (HTML + assets + vídeos). Dos opciones sencillas:

- **Netlify Drop**: entra en <https://app.netlify.com/drop> y arrastra la carpeta `juego/`. Te da un enlace al momento.
- **GitHub Pages**: sube el proyecto a GitHub, entra en *Settings → Pages*, elige la rama principal y publica. La dirección será `https://TU-USUARIO.github.io/TU-REPO/juego/`.

También puedes abrir `index.html` de la raíz: redirige al juego.

## Para papás y mamás

- **Practicar un nivel concreto**: añade `?level=1`, `?level=2`, `?level=3` o `?level=4` a la dirección. Por ejemplo: `.../juego/index.html?level=2`.
- **Ver el final directamente**: `.../juego/index.html?level=4&collect=1`.
- **Ver el mapa con progreso de ejemplo**: `.../juego/index.html?demo=1&screen=map`.
- **Ver la pantalla de victoria**: `.../juego/index.html?demo=1&screen=win`.
- **Probar el modo fiesta**: `.../juego/index.html?screen=endless`.
- **Borrar el progreso**: abre la consola del navegador y ejecuta `localStorage.removeItem('lpm-save-v1')`, luego recarga.

## Estructura

```
juego/
  index.html          el juego completo
  assets/             sprites recortados, vídeos comprimidos y postales del mapa
sprites/              sprites originales (sin tocar)
Objetos/              caramelos y obstáculos originales (sin tocar)
Video/                vídeos originales (sin tocar)
escenarios/           fondos y fotos de Teruel (sin tocar)
index.html            redirección a juego/
```

## Créditos

- Sprites, vídeos e imágenes de referencia: materiales de la Peña Los Marinos y de Teruel.
- Música y sonidos: sintetizados en el propio juego.
- Hecho con cariño para la Vaquilla del Ángel. **¡Viva Teruel y viva la Vaquilla!**
