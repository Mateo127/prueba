# SaludConecta 🏥

[![Deploy Status](https://api.netlify.com/api/v1/badges/your-site-id/deploy-status)](https://app.netlify.com/sites/your-site-name/deploys)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.2.0-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.2.2-blue.svg)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-blue.svg)](https://tailwindcss.com/)

> Plataforma de telemedicina moderna y segura que conecta pacientes y profesionales de la salud a través de tecnología de vanguardia.

**SaludConecta** es una aplicación web progresiva (PWA) desarrollada con React y TypeScript que revoluciona la atención médica mediante consultas virtuales, gestión inteligente de citas y recursos educativos verificados.

## ✨ Características Principales

### 🩺 **Consultas Médicas Virtuales**
- Videollamadas HD con tecnología WebRTC
- Chat en tiempo real estilo WhatsApp
- Compartir archivos médicos y estudios
- Grabación de consultas (opcional)

### 📅 **Gestión Inteligente de Citas**
- Calendario interactivo con disponibilidad en tiempo real
- Recordatorios automáticos por email y push notifications
- Sincronización con calendarios externos
- Gestión de citas recurrentes

### 👤 **Perfiles Personalizados**
- Historial médico completo y seguro
- Subida de documentos e imágenes médicas
- Configuraciones de privacidad granulares
- Dashboard personalizado por tipo de usuario

### 📚 **Recursos Educativos**
- Contenido médico verificado por profesionales
- Artículos categorizados por especialidad
- Videos educativos interactivos
- Sistema de favoritos y marcadores

### 🔐 **Seguridad y Privacidad**
- Autenticación multi-factor con Firebase Auth
- Encriptación end-to-end para chats
- Cumplimiento con regulaciones de salud (HIPAA-ready)
- Backup automático en la nube

## 🚀 Demo en Vivo

🌐 **[Ver Demo](https://saludconecta.netlify.app)** - Experimenta la aplicación completa

📱 **Responsive Design** - Optimizada para dispositivos móviles y desktop

## 🛠️ Instalación y Setup

### Prerrequisitos

- **Node.js** ≥ 18.0.0
- **npm** ≥ 9.0.0
- **Cuenta de Firebase** (para backend)
- **Cuenta de Netlify** (para deployment)

### 🔧 Instalación Local

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/saludconecta.git
cd saludconecta

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env.local
# Editar .env.local con tus credenciales de Firebase

# Iniciar servidor de desarrollo
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

### 🔑 Configuración de Firebase

1. **Crear proyecto en Firebase Console**
   ```bash
   # Visita https://console.firebase.google.com
   # Crea un nuevo proyecto
   # Habilita Authentication, Firestore y Storage
   ```

2. **Configurar variables de entorno**
   ```bash
   # Crea .env.local con tus credenciales:
   VITE_FIREBASE_API_KEY=your_api_key_here
   VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain_here
   VITE_FIREBASE_PROJECT_ID=your_project_id_here
   VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket_here
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id_here
   VITE_FIREBASE_APP_ID=your_app_id_here
   ```

Consulta la [guía completa de Firebase setup](./FIREBASE_SETUP.md) para instrucciones detalladas.

## 🌐 Deploy en Netlify

### Deploy Automático (Recomendado)

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/tu-usuario/saludconecta)

### Deploy Manual

1. **Build del proyecto**
   ```bash
   npm run build
   ```

2. **Deploy a Netlify**
   - Arrastra la carpeta `dist` a [netlify.com/drop](https://netlify.com/drop)
   - O conecta tu repositorio GitHub en Netlify Dashboard

### Configuración de Netlify

El archivo `netlify.toml` incluye:
- Redirects para SPA routing
- Headers de seguridad optimizados
- Configuración de caching inteligente
- Optimizaciones de performance

## 🛠️ Desarrollo Local

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Construir para producción
npm run build

# Vista previa de producción
npm run preview
```

## 📱 Tecnologías

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS v4
- **Backend**: Firebase (Auth, Firestore, Storage)
- **UI Components**: Radix UI + Shadcn/ui
- **Icons**: Lucide React
- **Animations**: Motion (Framer Motion)
- **Build Tool**: Vite
- **Deploy**: Netlify

## 🎨 Diseño

- **Paleta de Colores**: Azul primario (#2563EB), Verde acento (#10B981)
- **Tipografía**: Inter font family
- **Componentes**: Sistema de diseño modular inspirado en Duolingo y Notion
- **Responsive**: Mobile-first design

## 📱 Pantallas Implementadas

### 🎯 **Flujo de Usuario Completo (12 Pantallas)**

| Pantalla | Descripción | Estado |
|----------|-------------|---------|
| **Splash** | Pantalla de carga con animación del logo | ✅ Completa |
| **Onboarding 1-3** | Introducción interactiva a la plataforma | ✅ Completa |
| **Registro** | Formulario de registro con validación | ✅ Completa |
| **Login** | Autenticación segura con Firebase | ✅ Completa |
| **Dashboard** | Panel principal con estadísticas | ✅ Completa |
| **Perfil** | Gestión de información personal | ✅ Completa |
| **Chat** | Mensajería en tiempo real | ✅ Completa |
| **Calendario** | Gestión de citas médicas | ✅ Completa |
| **Recursos** | Contenido educativo categorizado | ✅ Completa |
| **Configuraciones** | Ajustes de la aplicación | ✅ Completa |
| **Videollamada** | Consultas virtuales WebRTC | ✅ Completa |

## 🏗️ Arquitectura del Proyecto

```
saludconecta/
├── 📱 Frontend (React + TypeScript)
│   ├── components/
│   │   ├── screens/         # 🖥️ Pantallas principales
│   │   ├── ui/             # 🎨 Componentes reutilizables
│   │   └── figma/          # 🎭 Componentes importados
│   ├── services/           # 🔧 Lógica de negocio
│   ├── styles/            # 💅 Estilos globales
│   └── types/             # 📝 Definiciones TypeScript
├── 🔥 Backend (Firebase)
│   ├── Authentication     # 🔐 Gestión de usuarios
│   ├── Firestore         # 💾 Base de datos NoSQL
│   ├── Storage           # 📁 Archivos y multimedia
│   └── Functions         # ⚡ Funciones serverless
├── 🚀 Deploy (Netlify)
│   ├── CI/CD Pipeline    # 🤖 Automatización
│   ├── Environment Vars  # 🔑 Configuración segura
│   └── Edge Functions    # ⚡ Funciones edge
└── 📊 Monitoring
    ├── Analytics         # 📈 Google Analytics
    ├── Performance       # ⚡ Lighthouse CI
    └── Error Tracking    # 🐛 Sentry (próximamente)
```

## 🎨 Sistema de Diseño

### Paleta de Colores
```css
/* Colores Principales */
--salud-blue: #2563eb     /* Azul primario - confianza y profesionalismo */
--salud-green: #10b981    /* Verde acento - salud y bienestar */
--salud-light-gray: #f8fafc /* Gris claro - fondos suaves */
--salud-gray: #64748b     /* Gris medio - texto secundario */
--salud-dark: #1a1a1a     /* Negro suave - texto principal */
```

### Tipografía
- **Fuente**: Inter (Google Fonts)
- **Pesos**: 300, 400, 500, 600, 700
- **Jerarquía**: H1-H4 con line-height optimizado

### Componentes UI
Basado en **Shadcn/UI** y **Radix UI** para:
- ♿ Accesibilidad nativa
- 🎨 Consistencia visual
- 🔧 Personalización fácil
- 📱 Responsividad automática

## 🚀 Performance & SEO

### Métricas de Performance
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Time to Interactive**: < 3.5s
- **Cumulative Layout Shift**: < 0.1

### Optimizaciones Implementadas
- ⚡ **Code Splitting** automático con Vite
- 🖼️ **Image Optimization** con ImageWithFallback
- 📦 **Bundle Analysis** y tree shaking
- 🗄️ **Caching** inteligente con Service Worker
- 🎯 **Lazy Loading** de componentes pesados

### SEO Ready
- 📝 Meta tags completos
- 🏷️ Schema markup para contenido médico
- 🗺️ Sitemap automático
- 🤖 robots.txt optimizado

## 🔧 Scripts Disponibles

```bash
# 🚀 Desarrollo
npm run dev              # Servidor de desarrollo con HMR
npm run preview          # Vista previa de build de producción

# 🏗️ Build y Deploy
npm run build            # Build optimizado para producción
npm run deploy           # Deploy directo a Netlify

# 🧹 Calidad de Código
npm run lint             # Verificar problemas de ESLint
npm run lint:fix         # Corregir problemas automáticamente
npm run type-check       # Verificar tipos TypeScript
npm run format           # Formatear código con Prettier
npm run format:check     # Verificar formato sin cambios

# 🧪 Testing (próximamente)
npm run test             # Ejecutar tests unitarios
npm run test:coverage    # Coverage report
npm run test:e2e         # Tests end-to-end
```

## 🌐 Integración Continua

### GitHub Actions Workflow
- ✅ **Lint & Type Check** en cada PR
- 🏗️ **Build automático** para validar cambios
- 🚀 **Deploy automático** a staging/production
- 📊 **Lighthouse CI** para auditorías de performance
- 🔐 **Security scanning** con CodeQL

### Branches y Deploy
- `main` → 🌐 **Producción** (saludconecta.netlify.app)
- `develop` → 🧪 **Staging** (staging-saludconecta.netlify.app)
- `feature/*` → 🔧 **Preview builds** automáticos

## 📊 Monitoreo y Analytics

### Herramientas Configuradas
- 📈 **Google Analytics 4** - Comportamiento de usuarios
- ⚡ **Lighthouse CI** - Performance automático
- 🔍 **Sentry** - Error tracking (próximamente)
- 📱 **Firebase Analytics** - Eventos personalizados

### Métricas Clave
- 👥 Usuarios activos diarios/mensuales
- 📞 Consultas completadas
- ⏱️ Tiempo promedio de sesión
- 📱 Dispositivos y navegadores más usados

## 🤝 Contribuir al Proyecto

¡Las contribuciones son bienvenidas! Por favor lee nuestra [Guía de Contribución](./CONTRIBUTING.md) para conocer:

- 📋 Proceso de Pull Requests
- 🎨 Estándares de código
- 🐛 Cómo reportar bugs
- 💡 Cómo solicitar features

### Quick Start para Contribuidores
```bash
# 1. Fork y clona el repo
git clone https://github.com/tu-usuario/saludconecta.git

# 2. Instala dependencias
npm install

# 3. Crea tu rama
git checkout -b feature/mi-nueva-feature

# 4. Desarrolla y testa
npm run dev

# 5. Verifica calidad
npm run lint && npm run type-check

# 6. Commit y push
git commit -m "feat: añadir nueva funcionalidad"
git push origin feature/mi-nueva-feature
```

## 📞 Soporte y Contacto

### 🆘 ¿Necesitas Ayuda?
- 📖 **Documentación**: Revisa nuestras [guías detalladas](./docs/)
- 🐛 **Bugs**: Abre un [issue en GitHub](https://github.com/tu-usuario/saludconecta/issues)
- 💬 **Preguntas**: [Discussions de GitHub](https://github.com/tu-usuario/saludconecta/discussions)

### 📧 Contacto Directo
- **General**: [contact@saludconecta.com](mailto:contact@saludconecta.com)
- **Desarrollo**: [dev@saludconecta.com](mailto:dev@saludconecta.com)
- **Soporte**: [support@saludconecta.com](mailto:support@saludconecta.com)

## 📜 Licencia

Este proyecto está bajo la **Licencia MIT** - ver el archivo [LICENSE](./LICENSE) para más detalles.

## 🙏 Agradecimientos

- **Firebase** por la infraestructura backend
- **Vercel** por el hosting y edge functions
- **Shadcn/UI** por los componentes base
- **Tailwind CSS** por el sistema de diseño
- **React Community** por las librerías increíbles

---

<div align="center">

**SaludConecta** - Conectando la salud del futuro 🏥💙

[![Hecho con ❤️](https://img.shields.io/badge/Hecho%20con-❤️-red.svg)](https://github.com/tu-usuario/saludconecta)
[![Orgullosamente Open Source](https://img.shields.io/badge/Orgullosamente-Open%20Source-blue.svg)](https://github.com/tu-usuario/saludconecta)

[🌐 **Ver Demo**](https://saludconecta.netlify.app) • [📖 **Documentación**](./docs/) • [🐛 **Reportar Bug**](https://github.com/tu-usuario/saludconecta/issues)

</div>