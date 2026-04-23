# Actividad practica: PWA inicial

Proyecto base de una PWA usando:

- Framework: Vue 3 (Vite)
- Libreria: Day.js

## Requisitos cubiertos

- Instalable desde navegador con boton visible de instalacion
- Soporte sin conexion mediante service worker
- Manifest con iconos 192x192 y 512x512
- Lista para ejecutar pruebas Lighthouse categoria PWA

## Ejecucion local

```bash
npm install
npm run dev
```

## Validacion de build

```bash
npm run build
```

## Probar modo instalable y offline

1. Ejecuta version de produccion:

```bash
npm run build
npm run preview -- --host 127.0.0.1 --port 4173
```

2. Abre `http://127.0.0.1:4173` en Chrome.
3. Haz clic en el boton `Instalar aplicacion`.
4. Para probar offline:

- Carga la app una vez conectado.
- Desconecta red (DevTools -> Network -> Offline).
- Recarga: el contenido principal debe seguir disponible.

## Lighthouse (categoria PWA)

Con el servidor preview encendido:

```bash
npx -p lighthouse@10 lighthouse http://127.0.0.1:4173 --only-categories=pwa --output=html --output-path=./lighthouse-pwa-report.html --chrome-flags="--headless"
```

Este comando genera `lighthouse-pwa-report.html` en la raiz del proyecto.

En Windows, si Lighthouse no detecta Chrome automaticamente, puedes usar Edge Chromium:

```powershell
$env:CHROME_PATH = 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe'
npx -p lighthouse@10 lighthouse http://127.0.0.1:4173 --only-categories=pwa --output=html --output-path=./lighthouse-pwa-report.html --chrome-flags="--headless"
```

## Evidencias a entregar

- Captura de la app instalada (ventana standalone o icono en sistema)
- Captura o archivo HTML del informe Lighthouse PWA
- Repositorio publicado en GitHub o GitLab
