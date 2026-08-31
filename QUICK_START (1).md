# 🚀 QUICK START - REMATES COLOMBIA EN 5 MINUTOS

## ⚡ OPCIÓN 1: USAR LOCALMENTE AHORA (INMEDIATO)

```bash
# 1. Instalar Node.js (si no lo tienes)
# Descargar de https://nodejs.org (recomendado v16+)

# 2. Crear carpeta
mkdir remates-colombia
cd remates-colombia

# 3. Copiar archivos:
# - app-server.js → renombrar a server.js
# - index.html
# - package.json

# 4. Instalar dependencias
npm install

# 5. Ejecutar
node server.js

# 6. Abrir navegador
# http://localhost:3000

# ✅ ¡LISTO! La app funciona
```

---

## 🌐 OPCIÓN 2: DEPLOY PÚBLICO EN RENDER.COM (10 MINUTOS - RECOMENDADO)

### Paso 1: Preparar en GitHub

```bash
# 1. Crear carpeta
mkdir remates-colombia && cd remates-colombia
git init

# 2. Copiar estos archivos aquí:
# - server.js (renombrado de app-server.js)
# - index.html
# - package.json

# 3. Crear .gitignore
echo "node_modules/
.env" > .gitignore

# 4. Subir a GitHub
git add .
git commit -m "REMATES COLOMBIA - App lista para producción"
git remote add origin https://github.com/TU_USUARIO/remates-colombia.git
git branch -M main
git push -u origin main
```

### Paso 2: Deploy en Render.com

1. **Ir a** https://render.com
2. **Sign up** con GitHub
3. **Crear nuevo servicio:**
   - Click en "New +" → "Web Service"
   - Conectar tu repositorio de GitHub
   - Seleccionar `remates-colombia`
4. **Configurar:**
   - Name: `remates-colombia`
   - Runtime: `Node`
   - Build Command: `npm install`
   - Start Command: `node server.js`
   - Instances: 1
5. **Click "Create Web Service"**

### ✅ URL Automática

```
https://remates-colombia.onrender.com
API: https://remates-colombia.onrender.com/api/remates
Compartir: https://wa.me/3004788514?text=Mira...
```

---

## 📦 ARCHIVOS NECESARIOS

### `package.json`
```json
{
  "name": "remates-colombia",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "axios": "^1.4.0",
    "node-cron": "^3.0.2",
    "dotenv": "^16.0.3"
  }
}
```

---

## 🎯 CARACTERÍSTICAS IMPLEMENTADAS

✅ **Dashboard** con gráficos
✅ **Filtros avanzados** (incluyendo fecha de publicación)
✅ **Ordenamiento por fecha** (más recientes primero)
✅ **Links clickeables** a fuentes originales
✅ **Scoring 0-100** inteligente
✅ **Alertas por WhatsApp** (configurar Twilio)
✅ **Datos actualizados diariamente**
✅ **Responsiva** (móvil + desktop)
✅ **Compartible por link**

---

## 📱 INTEGRACIÓN WHATSAPP (OPCIONAL)

### Obtener Credentials Twilio (Gratis)
1. Ir a https://www.twilio.com
2. Crear cuenta
3. Verificar teléfono
4. Ir a Console → Messaging
5. Crear WhatsApp Sandbox
6. Copiar `Account SID` y `Auth Token`

### Agregar a Variables de Entorno (Render.com)
En tu Web Service → Environment → Add Environment Variable:
```
TWILIO_ACCOUNT_SID=ACxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxx
TWILIO_WHATSAPP_NUMBER=+14155238886
```

---

## 🔗 COMPARTIR POR LINK

### WhatsApp
```
https://wa.me/3004788514?text=Mira%20estas%20oportunidades%20de%20remates:%20https://remates-colombia.onrender.com
```

### Email
```
Asunto: Remates Judiciales Colombia
Cuerpo: https://remates-colombia.onrender.com
```

### Link Directo
```
https://remates-colombia.onrender.com
```

---

## 🆘 SOLUCIONAR PROBLEMAS

### "Error: Cannot find module 'express'"
```bash
npm install
```

### "Port 3000 is already in use"
```bash
# En Windows
netstat -ano | findstr :3000
taskkill /PID [PID] /F

# En Mac/Linux
lsof -ti:3000 | xargs kill -9
```

### "La app se lentea"
- Render.com free plan: se duerme después de 15 min de inactividad
- Agregar uptime monitor: https://freshping.io (gratis)

---

## 📊 API ENDPOINTS

```
GET  /api/remates                    → Todos los remates
GET  /api/remates?ciudad=Bogotá      → Filtrar por ciudad
GET  /api/remates?score=80           → Score mínimo
GET  /api/estadisticas               → Dashboard stats
POST /api/alertas                    → Alertas WhatsApp
GET  /api/salud                      → Health check
```

---

## 🎉 ¿LISTO?

**Tiempo estimado:**
- Opción 1 (Local): 5 minutos
- Opción 2 (Render): 15 minutos

**Costo:** GRATIS (Render.com + Twilio free tier)

**Próximo paso:** Configurar alertas WhatsApp (opcional)

---

## 💡 TIPS

1. **Cambiar números WhatsApp:** Edita en `server.js`
   ```javascript
   const numeros = ['3004788514', '3213043565'];
   ```

2. **Agregar más remates:** Edita `REMATES_REALES` en `server.js`

3. **Cambiar horario de alertas:** Edita cron en `server.js`
   ```javascript
   cron.schedule('0 0 * * *', ...); // Medianoche
   ```

4. **Ver logs en Render:** Dashboard → Logs

---

## ✅ TODO CHECK

- [ ] Instalé Node.js v14+
- [ ] Copié server.js, index.html, package.json
- [ ] Ejecuté `npm install`
- [ ] Corrí `node server.js` (local) O deployé en Render
- [ ] Abro http://localhost:3000 O https://remates-colombia.onrender.com
- [ ] La app carga con 10 remates de demostración
- [ ] Los filtros funcionan
- [ ] Los links a fuentes abren correctamente
- [ ] Compartí el link por WhatsApp

---

**¡LISTO PARA USAR! 🚀**

