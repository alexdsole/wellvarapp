# WellCalc — App Instalable de TVD y Gradientes (Android / Offline)

## Qué incluye este paquete
- `index.html`: Aplicación completa (100 % sin dependencias externas) con:
  1. **TVD por Interpolación (Survey):** Calcula el TVD para cualquier profundidad MD intermedia y permite pegar tablas desde Excel.
  2. **TVD por Ángulo / Inclinación:** Calcula ΔTVD y TVD mediante Tangencial Balanceado, Curvatura Mínima (2D) y Tangencial simple.
  3. **Tabla y Gráfica de Gradientes:** Calcula gradiente intervalar (`ΔP/ΔTVD` o `ΔP/ΔMD`), gradiente acumulado, clasificación automática de fluido (`Gas`, `Petróleo`, `Agua`, `Transición`) y curva Presión vs. TVD.
  4. **Exportación:** Copia resumen técnico listo para reporte o descarga en `.csv`.
- `manifest.json` + `sw.js` + `icon.svg`: Configuración PWA para instalarla con ícono nativo en Android y usarla **sin internet**.

---

## Opción 1: Instalarla directo en Android en 1 minuto (PWA)
1. Sube esta carpeta a cualquier hosting estático gratuito (por ejemplo **GitHub Pages**, **Netlify** o **Vercel**) o sírvela por HTTPS.
2. Abre el enlace en **Google Chrome** desde tu teléfono Android.
3. Pulsa el botón **"Instalar App"** (o menú `⋮` → **"Instalar aplicación"** / **"Agregar a la pantalla principal"**).
4. Quedará instalada con su ícono en tu escritorio y funcionará **100 % offline** en campo.

---

## Opción 2: Generar un archivo `.apk` instalable con Capacitor (Ubuntu / PC)
Si deseas el archivo `.apk` tradicional para compartirlo o instalarlo sin navegador:

```bash
mkdir wellcalc-apk && cd wellcalc-apk
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init WellCalc com.alexis.wellcalc --web-dir=www
mkdir www
# Copia index.html, manifest.json, sw.js e icon.svg dentro de www/
npx cap add android
npx cap sync
cd android && ./gradlew assembleDebug
```
El instalador quedará listo en `android/app/build/outputs/apk/debug/app-debug.apk`.
