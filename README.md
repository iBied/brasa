<p align="center"><img src="logo.png" alt="Brasa" width="150"></p>

# Brasa · iBied 🔥

La pantalla de inicio para consolas Android: tus juegos, tus emuladores y tus apps, con mando o con el dedo. Para consolas de **dos pantallas** y de **una**.

**[⬇️ Descargar Brasa.apk](https://github.com/iBied/brasa/releases/latest/download/Brasa.apk)** · Android 12 o superior

<p align="center"><img src="capturas/dos-pantallas.jpg" alt="Brasa en una consola de dos pantallas, con tres temas" width="100%"></p>

## Qué hace
- **Tus juegos, por consola.** Elige tu carpeta de ROMs (en la memoria interna, la microSD o las dos) y Brasa los ordena. Tocas uno y se abre directamente en su emulador.
- **Tú decides con qué emulador se abre cada consola.** Brasa reconoce los que tienes instalados y te pregunta. Si usas otro, lo eliges en *Juegos y emuladores*.
- **Seis temas:** iBied, Paneles, Cruz, Fila (claro u oscuro), Burbujas y Mosaico. A cada uno le cambias el color y el fondo, con una imagen, un GIF o un vídeo.
- **Carátulas y fondos de tus juegos**, con tu clave gratuita de [SteamGridDB](https://www.steamgriddb.com).
- **Rendimiento:** FPS, CPU, GPU, RAM y batería. Con dos pantallas sale abajo mientras juegas; con una, en una línea encima del juego.
- **Música:** controla lo que suena sin salir del juego.
- **Luces LED** de los joysticks con el color del tema, en las consolas que lo permiten.
- **A tu orden:** mantén pulsado y arrastra, fija al principio lo que quieras y cambia nombres e iconos.
- **Cerrar por completo** un juego o una app desde el menú.

| iBied | Paneles | Cruz |
|:-:|:-:|:-:|
| <img src="capturas/tema-ibied.jpg" alt="Tema iBied"> | <img src="capturas/tema-paneles.jpg" alt="Tema Paneles"> | <img src="capturas/tema-cruz.jpg" alt="Tema Cruz"> |
| **Fila** | **Burbujas** | **Mosaico** |
| <img src="capturas/tema-fila.jpg" alt="Tema Fila"> | <img src="capturas/tema-burbujas.jpg" alt="Tema Burbujas"> | <img src="capturas/tema-mosaico.jpg" alt="Tema Mosaico"> |

## Cómo empezar
1. Descarga [Brasa.apk](https://github.com/iBied/brasa/releases/latest/download/Brasa.apk), instálala y ábrela.
2. Acepta que sea tu **pantalla de inicio**. Con dos pantallas, ocupa las dos.
3. Elige tu **carpeta de juegos**. Dentro tiene que haber una carpeta por consola: `gba`, `psp`, `ps2`, `switch`…
4. Di con qué **emulador** juegas a cada consola.
5. Si quieres carátulas, pega tu clave de SteamGridDB en *Personalizar*.

<p align="center"><img src="capturas/juegos-y-emuladores.jpg" alt="Elegir el emulador de cada consola" width="49%"> <img src="capturas/color.jpg" alt="Cambiar el color del tema" width="49%"></p>

Brasa no trae juegos, ROMs ni carátulas: usa los tuyos.

## Con el mando
| Botón | Qué hace |
|---|---|
| **A** | Abrir |
| **B** | Volver |
| **X** (o mantener pulsado) | Opciones del juego o de la app |
| **Y** | Rendimiento |
| **L1 / R1** | Juegos, Emuladores y Apps |
| **START** | Menú |

## FPS del juego
Android pide un permiso especial, que se da una sola vez:
- **AYN y Retroid:** en el medidor, *Activar FPS del juego* → *Activar ahora*. No hace falta un PC.
- **Anbernic RG DDS y otras:** con la depuración USB activada, desde un PC:
```
adb shell pm grant com.ibied.fondo android.permission.DUMP
```

## A tener en cuenta
- Probada en **AYN Thor**, **AYN Odin 3 Portal**, **Retroid Pocket Duo**, **Retroid Pocket Flip 2** y **Anbernic RG DDS**.
- Reconoce muchos emuladores, pero no todos están probados. Si alguno no abre el juego, cuéntanoslo.
- En la **RG DDS**, Android no deja leer la CPU ni cambiar las luces, y para cerrar una app del todo se abre su ficha de Android.
- Un vídeo o un GIF de fondo gasta más batería que una imagen.
- Si el reproductor pide el acceso a notificaciones y sale **«Ajuste restringido»**: abre la información de la app → menú **⋮** → *Permitir ajustes restringidos*. Android lo pide para saber qué suena; Brasa no lee ni guarda tus notificaciones.
- Brasa te avisa cuando hay una versión nueva. También puedes mirarlo en el menú → *Buscar actualizaciones*.

## Sugerencias y fallos
En el menú → *Sugerencias y fallos*, o en **apps@ibied.com**.

▶ [Suscríbete a iBied en YouTube](https://www.youtube.com/@iBied?sub_confirmation=1)
