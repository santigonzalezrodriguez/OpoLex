# OpoLex — Clon HTML/JS autocontenido

Este es un clon fiel de la app React/TSX del repo `santigonzalezrodriguez/OpoLex`,
reescrito como **2 archivos estáticos** (`index.html` + `app.js`), sin build step,
listos para subir tal cual a GitHub Pages, Firebase Hosting o cualquier hosting estático.

## Qué incluye (fiel al original)

- Flujo de lección estilo Duolingo: 10 preguntas por sesión, +10 XP por
  acierto, racha diaria, repaso automático de preguntas falladas mezcladas con nuevas.
  **Sin sistema de corazones/vidas** — puedes fallar todo lo que quieras sin perder acceso.
- Selector de temas (uno, varios, o "Test Aleatorio" con todo el banco).
- Estadísticas globales (XP/racha/precisión + gráfica semanal con Chart.js) y por tema.
- Pestaña de preguntas derogadas/modificadas con buscador.
- Panel de administrador (solo `santigonzalezrodriguez@gmail.com`):
  - Gestión de oposiciones (crear / renombrar / eliminar).
  - Crear temas pegando un JSON de preguntas, añadir más preguntas a un tema existente,
    ver/editar/derogar/eliminar preguntas — mismo parser tolerante que el original
    (acepta un array JSON, un objeto con un array dentro, o varios bloques JSON pegados seguidos).
  - Gestión de alumnos autorizados (email + oposición asignada).
- Persistencia real en tu proyecto Firebase (`effective-relic-152015`), mismas
  colecciones que ya usa la app: `users/{uid}/stats/main`, `global_themes`,
  `oppositions`, `authorized_emails`. Las Firestore Rules del repo ya son compatibles
  tal cual (no dependen de Google como proveedor de login).
- Mascota personalizable: pulsa el lápiz ✏️ junto a la imagen de la mascota para subir tu
  propia foto (se recorta a cuadrado y se comprime automáticamente). Se guarda en tu perfil
  de Firestore, así que te sigue en cualquier dispositivo donde inicies sesión. Botón para
  restaurar el emoji 🐐 por defecto en cualquier momento.
- **PWA instalable**: se puede "Añadir a pantalla de inicio" en móvil o instalar como app
  de escritorio (icono propio, pantalla completa sin barra del navegador).
- **Funciona sin conexión** una vez has iniciado sesión al menos una vez con internet:
  Firestore cachea tus temas, preguntas y estadísticas en el propio dispositivo
  (IndexedDB) y sincroniza solo los cambios en cuanto recuperas conexión; el Service
  Worker cachea la app en sí para que cargue offline.

## Qué cambia respecto al original

- **Login**: email + contraseña (Firebase Auth) en vez de Google Sign-In, más un modo
  "Invitado (Demo)" que funciona 100% local (localStorage, sin tocar tu Firebase).
- **Sin Google Drive ni generación de preguntas con Gemini**: como me confirmaste,
  ya no se usan — las preguntas se cargan siempre a mano vía JSON.
- **Mascota**: emoji 🐐 por defecto, pero ahora es editable desde la propia app
  (botón ✏️ junto a la mascota) — ya no hace falta tocar código para poner tu imagen.
- Un único `index.html` responsive (mismo layout que el original: grid de 12 columnas que
  colapsa a una sola columna en móvil). Los únicos archivos adicionales son los que exige
  el estándar PWA y no se pueden meter dentro del HTML: `manifest.json`, `sw.js`
  (Service Worker) y dos iconos (`icon-192.png` / `icon-512.png`). Sube los 6 archivos
  juntos a la misma carpeta.

## Antes de usarlo: 1 paso obligatorio en Firebase

Tienes que **activar el proveedor de email/contraseña**:

1. Ve a [Firebase Console](https://console.firebase.google.com/) → proyecto `effective-relic-152015`.
2. **Authentication → Sign-in method** → habilita **Correo electrónico/contraseña**.
3. Tu cuenta admin (`santigonzalezrodriguez@gmail.com`) necesita crearse una vez desde
   la pantalla de "Crear cuenta" de la app (con la contraseña que quieras) — al ser el
   email admin, se salta la comprobación de la lista blanca automáticamente.
4. Para dar acceso a un alumno nuevo: inicia sesión como admin → pestaña "Mis Temas" →
   "Gestión de Alumnos" → añade su correo. Luego ese alumno ya puede crear su cuenta
   con "Crear cuenta" usando ese mismo correo.

## Cómo desplegarlo

Igual que GEOmaps: sube `index.html` y `app.js` a un repo de GitHub y activa GitHub Pages,
o arrástralos a Firebase Hosting / Netlify / Vercel. No necesitan build ni `npm install`.

## Formato del JSON de preguntas (sin cambios respecto al original)

```json
[
  {
    "questionText": "¿Cuál es la capital de España?",
    "options": ["Barcelona", "Madrid", "Sevilla", "Valencia"],
    "correctOptionIndex": 1,
    "explanation": "Madrid es la capital de España según el artículo 5 de la Constitución.",
    "hint": "Piensa en la sede del Gobierno.",
    "wrongOptionsExplanations": ["Barcelona es la capital de Cataluña.", "", ""],
    "isDerogated": false
  }
]
```

Campos obligatorios: `questionText`, `options` (mínimo 2), `correctOptionIndex`, `explanation`.
El resto son opcionales. Puedes pegar varios JSON seguidos y el parser los detecta todos.
