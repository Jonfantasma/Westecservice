# WestecService - Sistema de Gestión

Sistema completo de gestión para servicios de reparación de equipos electrónicos.

## 🚀 Despliegue en Netlify

### Opción 1: Despliegue Rápido desde la Interfaz Web

1. Ve a [netlify.com](https://www.netlify.com/) e inicia sesión
2. Haz clic en **"Add new site"** → **"Deploy manually"**
3. Arrastra toda la carpeta del proyecto a la zona de arrastre
4. Netlify desplegará automáticamente tu sitio

### Opción 2: Despliegue desde GitHub

1. Sube este proyecto a un repositorio de GitHub
2. En Netlify, haz clic en **"Add new site"** → **"Import an existing project"**
3. Conecta tu cuenta de GitHub
4. Selecciona el repositorio
5. Configuración de build:
   - **Build command:** (dejar vacío)
   - **Publish directory:** `.`
6. Haz clic en **"Deploy site"**

### Opción 3: Despliegue con Netlify CLI

```bash
# Instalar Netlify CLI
npm install -g netlify-cli

# Iniciar sesión
netlify login

# Desplegar
netlify deploy --prod
```

## 📋 Características

- ✅ Gestión de clientes
- ✅ Control de equipos
- ✅ Registro de reparaciones
- ✅ Generación de facturas
- ✅ Reportes y estadísticas
- ✅ Exportación a Excel
- ✅ Impresión de documentos
- ✅ Almacenamiento local (LocalStorage)

## 🔧 Configuración

No se requiere configuración adicional. La aplicación funciona completamente del lado del cliente usando:
- HTML5
- CSS3
- JavaScript Vanilla
- LocalStorage para persistencia de datos

## 📱 Compatibilidad

- ✅ Chrome/Edge (recomendado)
- ✅ Firefox
- ✅ Safari
- ✅ Responsive (móvil y escritorio)

## 🔒 Seguridad

Los datos se almacenan localmente en el navegador del usuario. No se envía información a servidores externos.

## 📄 Licencia

MIT License
