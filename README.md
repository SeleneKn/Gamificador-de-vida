# Pequeños pasos

Aplicación móvil de hábitos con progreso amable, guardado local y efectos visuales React. La interfaz y las reglas del juego están en JavaScript; React se usa para la capa de animaciones. Vite empaqueta React junto con la app para que funcione dentro de Android sin depender de una CDN.

## Requisitos

- Node.js LTS y npm.
- Android Studio con Android SDK instalado para generar y compilar la app Android.

## Ejecutar en el navegador

```powershell
npm install
npm run dev
```

Abre la dirección local que muestra Vite. El acceso por correo, Facebook y modo demo es una simulación local; no envía credenciales ni conecta servicios externos.

## Preparar Android

```powershell
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

`cap add android` se ejecuta una sola vez. Después de cambios web, usa `npm run android:sync`. En Android Studio puedes seleccionar **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Capacitor guarda el proyecto nativo en `android/`.

La preferencia de tema, sesión demo, avatar, tareas y progreso se guardan con `@capacitor/preferences` (y usan `localStorage` como respaldo web). No se pierden puntos por descansar o quitar una tarea. El bono de temperamento suma un 10% de XP en su afinidad.

## Estructura

- `index.html`: documento y puntos de montaje.
- `src/app.js`: pantallas, catálogo, tareas, persistencia y progresión.
- `src/effects.jsx`: efectos React para recompensas y niveles.
- `src/styles.css`: estilos adaptables, temas y áreas seguras.
- `capacitor.config.json`: configuración Android de Capacitor.
