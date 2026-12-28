# Speedmaster Web

Reloj analógico web con estilo de cronógrafo inspirado en el Omega Speedmaster. Muestra la hora actual, incluye un cronómetro funcional con pulsadores tocables y puede instalarse en Android como aplicación mediante un APK generado con PWABuilder.

## Características

- **Reloj analógico** con horas, minutos y segundos en tiempo real.
- **Bisel de cronógrafo** negro con escala de 60 marcas y números cada 5 minutos.
- **Subesferas** de cronógrafo:
  - 3 h: minutos transcurridos del cronómetro.
  - 6 h: horas transcurridas del cronómetro.
  - 9 h: segundos pequeños de la hora actual.
- **Segundero del cronógrafo** en naranja.
- **Lectura digital** de la hora y del cronómetro (minutos, segundos y centésimas).
- **Pulsadores tocables:**
  - Pulsador de las 2 h: inicia o detiene el cronómetro.
  - Pulsador de las 4 h: reinicia el cronómetro (solo cuando está detenido).
- **Funciona sin conexión** después de la primera carga, gracias al service worker.

## Estructura del proyecto

```
speedmaster/
├── index.html      # Aplicación completa (HTML, CSS y JavaScript)
├── manifest.json   # Configuración de la app instalable (PWA)
├── sw.js           # Service worker
├── icon-192.png    # Icono de 192 × 192 px
└── icon-512.png    # Icono de 512 × 512 px
```

## Uso en el navegador

1. Abre `index.html` en cualquier navegador moderno, o visita la URL publicada.
2. Toca el pulsador de las 2 h para iniciar el cronómetro.
3. Toca de nuevo ese pulsador para detenerlo.
4. Con el cronómetro detenido, toca el pulsador de las 4 h para reiniciarlo.

## Publicación con GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `speedmaster`.
2. Sube los cinco archivos de la carpeta del proyecto.
3. Ve a **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.
4. La app quedará disponible en `https://TU-USUARIO.github.io/speedmaster/`.

## Generar el APK con PWABuilder

1. Entra a [pwabuilder.com](https://www.pwabuilder.com) y pega la URL de tu app.
2. Pulsa **Start** y espera el análisis.
3. Ve a **Package for stores → Android → Generate package**.
4. Escribe un *Package ID* como `com.tunombre.speedmaster` y deja la firma en modo automático.
5. Descarga el `.zip`, pasa el `.apk` a tu celular e instálalo, aceptando **Instalar apps desconocidas**.

Guarda el archivo de firma (`signing.keystore` o `signing-key-info`) que viene en el zip. Lo necesitarás para publicar futuras actualizaciones con el mismo paquete.

## Personalización

Todos los colores, tamaños y posiciones están en `index.html`:

- `ORANGE` y `STEEL` controlan los colores del segundero y de los pulsadores.
- Las funciones `drawSubdial`, `drawPusher` y `draw` contienen el dibujo de cada elemento.
- La tolerancia de toque de los pulsadores está en la función `onTap`.
