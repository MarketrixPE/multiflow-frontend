# 🎨 Multiflow Frontend - Panel de Control WhatsApp

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Material-UI](https://img.shields.io/badge/Material--UI-0081CB?style=for-the-badge&logo=material-ui&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Panel de administración moderno para sistema de WhatsApp multicanal**

[📖 Documentación](#-documentación) • [🛠️ Instalación](#️-instalación) • [⚙️ Configuración](#️-configuración) • [📱 Características](#-características)

</div>

---

## 📋 Descripción

**Multiflow Frontend** es una aplicación React moderna que proporciona una interfaz de usuario intuitiva y potente para gestionar comunicaciones de WhatsApp a escala empresarial. Incluye chat en tiempo real, dashboards analíticos, gestión de campañas y mucho más.

### ✨ Características Principales

- 💬 **Chat en tiempo real** - Interfaz tipo WhatsApp Web con WebSocket
- 📊 **Dashboard analítico** - Métricas y KPIs con gráficos interactivos
- 🎫 **Gestión de tickets** - Kanban board para flujo de atención
- 👥 **CRM integrado** - Gestión completa de contactos
- 📢 **Campañas masivas** - Creación y seguimiento de envíos
- 🤖 **Constructor de chatbots** - Editor visual de flujos
- 🌙 **Modo oscuro** - Tema claro/oscuro configurable
- 🌐 **Multi-idioma** - Soporte i18n (ES, EN, PT)
- 📱 **Responsive** - Adaptado para móvil y desktop
- ⚡ **Tiempo real** - Updates instantáneos via WebSocket

---

## 🏗️ Arquitectura

```
src/
├── assets/                   # Imágenes, iconos, sonidos
├── components/               # Componentes React (214)
│   ├── Chat/                # Componentes de chat
│   ├── Ticket/              # Gestión de tickets
│   ├── Contact/             # Contactos
│   ├── Dashboard/           # Métricas
│   └── ...                  # Más componentes
├── context/                  # React Context (10)
│   ├── Auth/                # Autenticación
│   ├── WhatsApp/            # Estado WhatsApp
│   └── ...                  # Otros contextos
├── hooks/                    # Custom Hooks (30)
│   ├── useAuth.js           # Autenticación
│   ├── useTickets.js        # Tickets
│   └── ...                  # Más hooks
├── pages/                    # Páginas/Rutas (84)
│   ├── Login/               # Autenticación
│   ├── Dashboard/           # Panel principal
│   ├── Tickets/             # Gestión tickets
│   └── ...                  # Más páginas
├── services/                 # API Services
│   ├── api.js               # Axios config
│   └── socket.js            # Socket.io
├── translate/                # Traducciones i18n
├── utils/                    # Utilidades
└── styles/                   # Estilos globales
```

---

## 🛠️ Instalación

### Requisitos Previos

- **Node.js** >= 16.x
- **npm** >= 8.x o **yarn** >= 1.22

### Instalación Local

```bash
# Clonar repositorio
git clone https://github.com/TU_USUARIO/multiflow-frontend.git
cd multiflow-frontend

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con la URL del backend

# Iniciar en desarrollo
npm start
```

### Build de Producción

```bash
# Generar build optimizado
npm run build

# Los archivos estarán en /build
```

---

## ⚙️ Configuración

### Variables de Entorno

Crear archivo `.env`:

```env
# URL del Backend
REACT_APP_BACKEND_URL=https://api.tudominio.com

# Puerto de desarrollo (opcional)
PORT=3000

# Modo debug
REACT_APP_DEBUG=false
```

### Configuración del Backend

El frontend se conecta automáticamente al backend configurado en `REACT_APP_BACKEND_URL`. Asegúrate de que el backend permita CORS desde el dominio del frontend.

---

## 📱 Características Detalladas

### 🔐 Autenticación

- Login con email/password
- Recuperación de contraseña
- Gestión de sesiones
- Roles y permisos

### 💬 Chat en Tiempo Real

- Interfaz estilo WhatsApp Web
- Envío de texto, emojis, archivos
- Grabación de audio
- Vista previa de medios
- Respuestas rápidas
- Notas internas

### 📊 Dashboard

- Métricas de tickets
- Gráficos de rendimiento
- KPIs por agente
- Estadísticas de conversación
- Filtros por fecha

### 🎫 Gestión de Tickets

- Vista Kanban
- Filtros avanzados
- Asignación de agentes
- Etiquetas/Tags
- Prioridades
- SLA tracking

### 👥 CRM - Contactos

- Importación masiva (Excel/CSV)
- Campos personalizados
- Tags y segmentación
- Historial de conversaciones
- Datos de cumpleaños

### 📢 Campañas

- Creación de campañas
- Programación de envíos
- Plantillas de mensaje
- Métricas de entrega
- A/B Testing

### 🤖 Chatbot Builder

- Editor visual de flujos
- Condiciones y variables
- Integraciones API
- IA conversacional
- Transferencia a humano

### 🔌 Conexiones WhatsApp

- Múltiples números
- QR Code para conectar
- Estado de conexión
- Reconexión automática
- Logs de actividad

---

## 📦 Dependencias Principales

```json
{
  "react": "^16.13.1",
  "react-router-dom": "^5.2.0",
  "@material-ui/core": "^4.12.3",
  "@mui/material": "^5.10.13",
  "socket.io-client": "^4.7.4",
  "axios": "^0.21.1",
  "chart.js": "^3.9.1",
  "react-chartjs-2": "^4.3.1",
  "react-query": "^3.39.3",
  "formik": "^2.2.0",
  "yup": "^0.32.8",
  "i18next": "^19.8.2",
  "date-fns": "^2.16.1",
  "emoji-mart": "^3.0.0",
  "react-beautiful-dnd": "^13.1.1",
  "reactflow": "^11.7.4"
}
```

---

## 📦 Scripts Disponibles

```bash
# Desarrollo
npm start              # Iniciar servidor de desarrollo
npm run start:dev      # Desarrollo (Windows)

# Build
npm run build          # Build de producción
npm run builddev       # Build de desarrollo

# Testing
npm run test           # Ejecutar tests
npm run eject          # Eject de CRA (irreversible)
```

---

## 🐳 Docker

### Dockerfile

```dockerfile
# Build stage
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG REACT_APP_BACKEND_URL
ENV REACT_APP_BACKEND_URL=$REACT_APP_BACKEND_URL
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
}
```

### Docker Compose

```yaml
version: '3.8'
services:
  frontend:
    build:
      context: .
      args:
        - REACT_APP_BACKEND_URL=https://api.tudominio.com
    ports:
      - "80:80"
    restart: always
```

---

## 🎨 Temas y Personalización

### Colores del Tema

El sistema soporta personalización completa de colores:

- `primaryColorLight` - Color principal modo claro
- `primaryColorDark` - Color principal modo oscuro
- Logo personalizado (claro/oscuro)
- Favicon personalizable
- Nombre de la aplicación

### Configuración desde Backend

Los temas se configuran desde el panel de administración y se sincronizan automáticamente con todos los usuarios.

---

## 🌐 Internacionalización

Idiomas soportados:
- 🇪🇸 Español
- 🇧🇷 Portugués
- 🇺🇸 Inglés

```javascript
// src/translate/languages/
├── es.js    // Español
├── pt.js    // Portugués
└── en.js    // Inglés
```

---

## ⚡ Rendimiento

### Optimizaciones

- React.memo para componentes
- useMemo/useCallback
- Lazy loading de rutas
- Code splitting
- Virtualización de listas largas
- Cache de imágenes

### Límites de Memoria

```bash
# Build con más memoria
export NODE_OPTIONS='--max-old-space-size=4096'
npm run build
```

---

## 🔒 Seguridad

- ✅ Tokens JWT almacenados seguros
- ✅ Refresh token automático
- ✅ Sanitización de inputs
- ✅ CSP headers (vía nginx)
- ✅ HTTPS enforced

---

## 🧪 Testing

```bash
# Ejecutar tests
npm run test

# Tests con coverage
npm run test -- --coverage
```

---

## 🤝 Contribución

1. Fork el repositorio
2. Crea tu rama (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -am 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto es software privado.

---

<div align="center">

**Desarrollado con ❤️ para Multiflow**

Versión: **4.10.4**

[⬆ Volver arriba](#-multiflow-frontend---panel-de-control-whatsapp)

</div>
