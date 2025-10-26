# 🛰️ SkyTrack - Satellite Tracking Application

Una aplicación web moderna e interactiva para rastrear satélites en tiempo real, construida con Angular 20 y TailwindCSS.

![Angular](https://img.shields.io/badge/Angular-20.3-DD0031?style=flat&logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat&logo=typescript)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.1-38B2AC?style=flat&logo=tailwind-css)

## ✨ Características

- 🌍 **Visualización en Tiempo Real**: Mapa interactivo con Leaflet para rastrear satélites
- 🛰️ **Tracking de Satélites**: Seguimiento de múltiples satélites con datos TLE actualizados
- 📊 **Pases de Satélites**: Cálculo y visualización de pases visibles
- 🎯 **Sistema de Logros**: Gamificación con logros desbloqueables
- 🧠 **Quiz Educativo**: Aprende sobre satélites y el espacio
- 🎨 **UI Moderna**: Diseño responsivo con TailwindCSS 4
- ⚡ **SSR Ready**: Renderizado del lado del servidor con Angular SSR

## 🚀 Demo

[Ver Demo en Vivo](https://app-skytrack.vercel.app/) <!-- Agrega tu URL de Vercel aquí -->

## 📋 Requisitos Previos

- Node.js (v18 o superior)
- npm (v9 o superior)
- Angular CLI (v20.3.6)

## 🔧 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/sky.git
   cd sky/app
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Iniciar el servidor de desarrollo**
   ```bash
   npm start
   ```

4. **Abrir en el navegador**
   ```
   http://localhost:4200
   ```

## 📦 Scripts Disponibles

| Comando | Descripción |
|---------|-------------|
| `npm start` | Inicia el servidor de desarrollo |
| `npm run build` | Compila el proyecto para producción |
| `npm run build:clean` | Limpia y compila el proyecto |
| `npm run watch` | Compila en modo watch |
| `npm test` | Ejecuta las pruebas unitarias |
| `npm run serve:ssr:app` | Inicia el servidor SSR |

## 🏗️ Estructura del Proyecto

```
app/
├── src/
│   ├── app/
│   │   ├── components/     # Componentes reutilizables
│   │   ├── pages/          # Páginas de la aplicación
│   │   │   ├── home/       # Página principal con mapa
│   │   │   ├── passes/     # Pases de satélites
│   │   │   ├── achievements/ # Sistema de logros
│   │   │   ├── quiz-page/  # Quiz educativo
│   │   │   └── welcome/    # Página de bienvenida
│   │   ├── services/       # Servicios de Angular
│   │   ├── models/         # Interfaces y tipos
│   │   ├── data/           # Datos estáticos
│   │   └── constants/      # Constantes de la app
│   ├── public/             # Archivos estáticos
│   └── styles/             # Estilos globales
├── angular.json            # Configuración de Angular
├── package.json            # Dependencias del proyecto
├── tsconfig.json           # Configuración de TypeScript
└── vercel.json             # Configuración de Vercel
```

## 🛠️ Tecnologías Utilizadas

### Frontend
- **Angular 20.3** - Framework principal
- **TypeScript 5.9** - Lenguaje de programación
- **TailwindCSS 4.1** - Framework de estilos
- **RxJS 7.8** - Programación reactiva

### Librerías Principales
- **Leaflet 1.9.4** - Mapas interactivos
- **satellite.js 6.0.1** - Cálculos de órbitas satelitales
- **Express 5.1** - Servidor para SSR

### Herramientas de Desarrollo
- **Angular CLI 20.3.6** - Herramientas de desarrollo
- **Karma & Jasmine** - Testing
- **Prettier** - Formateo de código

## 🌐 Despliegue

### Vercel (Recomendado)

1. **Conectar con Vercel**
   ```bash
   npm install -g vercel
   vercel
   ```

2. **Configuración automática**
   - Framework: Angular
   - Build Command: `npm run build`
   - Output Directory: `dist/app/browser`

Para más detalles, consulta [DEPLOYMENT.md](app/DEPLOYMENT.md)

### Otros Proveedores

El proyecto también puede desplegarse en:
- Netlify
- Firebase Hosting
- AWS Amplify
- GitHub Pages

## 🎯 Características Principales

### 1. Rastreo de Satélites
- Visualización en tiempo real en mapa interactivo
- Datos TLE actualizados
- Información detallada de cada satélite

### 2. Cálculo de Pases
- Predicción de pases visibles
- Filtrado por ubicación del usuario
- Información de elevación y azimut

### 3. Sistema de Logros
- Logros desbloqueables
- Seguimiento de progreso
- Gamificación de la experiencia

### 4. Quiz Educativo
- Preguntas sobre satélites y espacio
- Sistema de puntuación
- Contenido educativo

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Convenciones de Código

- Seguimos la guía de estilo de Angular
- Prettier configurado para formateo automático
- TypeScript strict mode habilitado
- Componentes standalone preferidos

## 🐛 Reportar Bugs

Si encuentras un bug, por favor abre un [issue](https://github.com/tu-usuario/sky/issues) con:
- Descripción del problema
- Pasos para reproducirlo
- Comportamiento esperado
- Screenshots (si aplica)

## 👥 Autores

- **Lucas Sosa** - *Trabajo Inicial* - [Lucas-Maximiliano-Sosa-Vega](https://github.com/Lucas-Maximiliano-Sosa-vega)

## 🙏 Agradecimientos

- Datos TLE de [CelesTrak](https://celestrak.com/)
- Mapas por [Leaflet](https://leafletjs.com/)
- Cálculos orbitales por [satellite.js](https://github.com/shashwatak/satellite-js)

## 📞 Contacto

- Email: lucassosavega.ofi@gmail.com
- LinkedIn: [Lucas Sosa](https://www.linkedin.com/in/lucas-sosa-637584369/)

---

⭐ Si te gusta este proyecto, dale una estrella en GitHub!

🛰️ Hecho con ❤️ y Angular

