# Sistema de Control de Entregas

Aplicación web para la gestión y monitoreo de entregas con cuatro módulos:

- **Equipo de Reparto**: confirmación de entregas con foto y geolocalización, reporte de incidencias, registro de paradas por tráfico / refrigerio / mantenimiento, actualización de kilometraje.
- **Equipo Administrativo**: creación y gestión de rutas y entregas programadas, atención de solicitudes de reportes adicionales.
- **Supervisor**: dashboard en tiempo real con entregas por día / semana / mes por transporte, resumen fotográfico, kilometraje y horas por vehículo, y descarga de informes en Excel.
- **Cliente**: visualización del estado de su ruta de entrega y solicitud de reportes adicionales.

> **Importante**: los datos se guardan en el navegador de cada usuario (localStorage).
> Si necesitas que los datos sean compartidos entre todos los usuarios en tiempo real,
> se requiere conectar una base de datos (por ejemplo Supabase).

## Estructura del proyecto

El proyecto está dividido en 3 partes ZIP. Descomprime las tres partes **en la misma carpeta** para reconstruir el proyecto completo:

- **Parte 1 — Configuración**: archivos raíz del proyecto (package.json, vite, tailwind, index.html, punto de entrada).
- **Parte 2 — Páginas**: los cuatro módulos del sistema (`src/pages/`).
- **Parte 3 — Componentes y lógica**: componentes de interfaz (`src/components/ui/`), tipos de datos y almacenamiento (`src/types/`, `src/lib/`).

## Requisitos

- Node.js 18 o superior (solo para compilar localmente; en Vercel no necesitas instalar nada).

## Ejecutar en tu computadora

```bash
npm install
npm run dev
```

Abre http://localhost:5173

## Desplegar en Vercel

### Opción A — Desde la web de Vercel (la más fácil)

1. Sube la carpeta del proyecto a un repositorio en GitHub, GitLab o Bitbucket.
2. Entra a https://vercel.com y haz clic en **Add New → Project**.
3. Importa el repositorio. Vercel detecta Vite automáticamente:
   - Framework: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Haz clic en **Deploy**. Listo: obtendrás una URL pública.

### Opción B — Con la CLI de Vercel

```bash
npm install
npm install -g vercel
vercel
```

Sigue las instrucciones en pantalla.

## Compilar para producción localmente

```bash
npm run build
```

El resultado queda en la carpeta `dist/`.

## Restablecer los datos de demostración

En el módulo del Supervisor, al final de la página, hay un botón
**"Restablecer datos de demostración"** que regenera los datos de ejemplo.
