# Bench140 🏋️ — Versión web estática (para GitHub Pages)

Esta es la versión **sin servidor** de Bench140: todo el código es HTML,
CSS y JavaScript puro. Corre 100% en el navegador (también en el de tu
celular) y guarda tus datos en `localStorage`, en este mismo dispositivo.

## Cómo subirla a GitHub y usarla desde un link en el celular

1. **Creá un repositorio nuevo en GitHub** (por ejemplo `bench140`), público.
2. Subí estos 3 elementos a la raíz del repositorio (no en una subcarpeta):
   - `index.html`
   - `css/` (con `style.css` adentro)
   - `js/` (con `app.js` adentro)

   Podés hacerlo arrastrando los archivos en la web de GitHub
   ("Add file" → "Upload files"), o por git:
   ```bash
   git init
   git add .
   git commit -m "Bench140 web"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/bench140.git
   git push -u origin main
   ```

3. **Activá GitHub Pages**:
   - Andá a tu repo → **Settings** → **Pages** (menú izquierdo).
   - En "Build and deployment" → "Source", elegí **Deploy from a branch**.
   - En "Branch" elegí `main` y la carpeta `/ (root)`. Guardá.
   - Esperá 1-2 minutos. GitHub te va a mostrar un link como:
     ```
     https://TU_USUARIO.github.io/bench140/
     ```

4. **Abrí ese link desde el navegador de tu celular.** Ahí mismo podés
   guardarlo como acceso directo en la pantalla de inicio (en Chrome/Safari:
   menú → "Agregar a pantalla de inicio") para que se sienta como una app.

¡Listo! No necesitás instalar nada, ni tener la computadora prendida: el
link funciona siempre porque GitHub lo aloja.

## ⚠️ Importante sobre los datos

Como no hay backend, todo tu progreso (rutina, sesiones, 1RM, calendario)
se guarda en el `localStorage` de **ese navegador específico, en ese
celular específico**. Esto implica:

- Si abrís el link desde otro celular o navegador, vas a ver la app vacía
  (sin tu configuración previa).
- Si borrás los datos de navegación / caché del navegador, perdés el
  progreso.
- Modo incógnito/privado **no guarda nada** entre sesiones.

**Para protegerte:** usá el botón **"⬇ Exportar progreso (JSON)"** en la
pestaña Ajustes cada tanto (por ejemplo, una vez por semana). Te descarga
un archivo `bench140_backup.json` que podés guardar en Drive/Mail. Si
alguna vez perdés los datos o cambiás de dispositivo, usá
**"⬆ Importar progreso (JSON)"** con ese archivo para recuperar todo tal
cual estaba.

## Estructura del proyecto

```
bench140-web/
├── index.html       # Toda la interfaz (setup + app con pestañas)
├── css/
│   └── style.css    # Estilos, tema claro/oscuro, responsive
└── js/
    └── app.js        # TODA la lógica: catálogo de 36 ejercicios,
                       # generación de rutina por bloques de periodización,
                       # progresión automática de pesos, cálculo de 1RM
                       # (Epley/Brzycki), calendario, estadísticas,
                       # import/export, persistencia en localStorage.
```

## Funcionalidades incluidas

- Configuración inicial (edad, peso, altura, 1RM o test de 10RM,
  preferencia máquinas vs. peso libre, lesiones).
- Rutina automática Lunes a Viernes por bloques (Adaptación anatómica →
  Hipertrofia → Fuerza máxima → Transición/descarga), priorizando
  máquinas **y con énfasis extra en brazos** (bíceps/tríceps aparecen casi
  todos los días, con una serie extra de bonus respecto al resto de
  accesorios), ya que el tamaño de brazo es una prioridad tan importante
  como el 1RM de banca.
- Diseño **100% pensado para celular**: navegación inferior fija tipo app
  nativa, botones grandes (mínimo 44px de alto), una sola columna, sin
  dependencia de mouse/hover. No está optimizada para pantallas grandes a
  propósito.
- Sábado como día de recuperación: si marcás un día L-V como "no
  realizado", esa rutina se reprograma automáticamente al sábado si está
  libre.
- Registro de sesión (series, reps, peso, RPE, fallo) con progresión
  automática del peso sugerido para la próxima vez.
- Test de 1RM (Epley/Brzycki) recalculable cuando quieras.
- Calendario mensual con colores (verde = realizado, rojo = no
  realizado, amarillo = recuperación en sábado).
- Estadísticas: evolución del 1RM hacia el objetivo de 140 kg, volumen
  semanal por grupo muscular (con alerta de sobreentrenamiento — el
  límite de brazos se subió a propósito para permitir más volumen sin
  marcar alerta), récords personales, % de cumplimiento, alerta si
  llevás más de 3 días sin entrenar.
- Catálogo de 36 ejercicios (mayoría máquinas/poleas), editable: podés
  agregar, modificar o eliminar ejercicios, y pedir alternativas si una
  máquina está ocupada o por lesión.
- Tema claro/oscuro.
- Exportar/importar todo el progreso en un archivo JSON.

## Seguridad

Todo el texto ingresado por el usuario (lesiones, nombres de ejercicios
personalizados, notas) se sanea (se eliminan etiquetas HTML) antes de
guardarse, y se inserta en pantalla usando `textContent`/escape para
evitar XSS.
