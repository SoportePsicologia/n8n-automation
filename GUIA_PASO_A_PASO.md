# 🚀 Guía Paso a Paso: Subir n8n a Northflank

Esta guía te llevará paso a paso para desplegar tu proyecto n8n en Northflank.

---

## 📋 Paso 1: Crear cuenta en Northflank

1. Ve a [https://northflank.com](https://northflank.com)
2. Haz clic en **"Sign Up"** o **"Get Started"**
3. Crea tu cuenta (puedes usar GitHub, Google, o email)
4. Confirma tu email si es necesario
5. Inicia sesión en tu cuenta

---

## 📁 Paso 2: Preparar tu proyecto

Asegúrate de tener estos archivos en tu proyecto:
- ✅ `northflank.yaml` (ya lo tienes)
- ✅ `Dockerfile` (ya lo tienes)
- ✅ `.northflankignore` (ya lo tienes)

**Nota:** Los archivos `n8n_data/` NO se subirán (están en `.northflankignore`), lo cual es correcto.

---

## 🆕 Paso 3: Crear un nuevo proyecto en Northflank

1. Una vez dentro de Northflank, haz clic en el botón **"+ New Project"** o **"Create Project"**
2. Dale un nombre a tu proyecto (ej: `n8n-automation`)
3. Haz clic en **"Create"**

---

## 🐳 Paso 4: Crear un nuevo servicio

1. Dentro de tu proyecto, haz clic en **"+ Add Service"** o **"New Service"**
2. Selecciona **"Deploy from Git"** o **"Deploy from Dockerfile"**
   - **Opción A - Si tienes Git:** Conecta tu repositorio
   - **Opción B - Si NO tienes Git:** Usa "Deploy from Dockerfile" y sube los archivos manualmente

### Si eliges "Deploy from Git":
1. Conecta tu cuenta de GitHub/GitLab/Bitbucket
2. Selecciona el repositorio donde está tu proyecto
3. Selecciona la rama (generalmente `main` o `master`)
4. Northflank detectará automáticamente el `northflank.yaml`

### Si eliges "Deploy from Dockerfile":
1. Haz clic en **"Upload Files"** o **"Manual Upload"**
2. Sube estos archivos:
   - `northflank.yaml`
   - `Dockerfile`
   - `.northflankignore`
3. Asegúrate de que Northflank detecte el `northflank.yaml`

---

## ⚙️ Paso 5: Configurar el servicio

### 5.1 Configurar la imagen base
- En la sección **"Image"** o **"Docker Image"**, asegúrate de que esté: `n8nio/n8n:1.108.2`
- Si usas `northflank.yaml`, esto ya está configurado automáticamente

### 5.2 Configurar el puerto
- Busca la sección **"Ports"** o **"Expose Port"**
- Asegúrate de que el puerto sea **5678**
- El protocolo debe ser **HTTP**
- Si usas `northflank.yaml`, esto ya está configurado

### 5.3 Configurar el volumen persistente
1. Ve a la sección **"Volumes"** o **"Storage"**
2. Haz clic en **"Add Volume"** o **"Create Volume"**
3. Configura:
   - **Nombre del volumen:** `n8n-data`
   - **Tamaño:** `10 GB` (mínimo recomendado)
   - **Ruta de montaje:** `/home/node/.n8n`
4. Guarda la configuración

---

## 🔐 Paso 6: Configurar variables de entorno

1. Ve a la sección **"Environment Variables"** o **"Env Vars"**
2. Haz clic en **"Add Variable"** o **"+ Add"**
3. Agrega estas variables **UNA POR UNA**:

   **Variable 1:**
   - **Nombre:** `N8N_BINARY_DATA_MODE`
   - **Valor:** `filesystem`
   - Haz clic en **"Add"** o **"Save"**

   **Variable 2:**
   - **Nombre:** `N8N_PROTOCOL`
   - **Valor:** `https`
   - Haz clic en **"Add"** o **"Save"`

   **Variable 3:**
   - **Nombre:** `TZ`
   - **Valor:** `UTC` (o tu zona horaria, ej: `America/Mexico_City`, `Europe/Madrid`)
   - Haz clic en **"Add"** o **"Save"**

   **Variable 4:**
   - **Nombre:** `N8N_HOST`
   - **Valor:** Por ahora deja un valor temporal como `https://tu-servicio.northflank.app`
   - **⚠️ IMPORTANTE:** Después del despliegue, actualizarás esto con la URL real
   - Haz clic en **"Add"** o **"Save"**

   **Variable 5:**
   - **Nombre:** `WEBHOOK_URL`
   - **Valor:** El mismo que `N8N_HOST` (por ahora `https://tu-servicio.northflank.app`)
   - **⚠️ IMPORTANTE:** Después del despliegue, actualizarás esto con la URL real
   - Haz clic en **"Add"** o **"Save"**

---

## 💾 Paso 7: Configurar recursos (opcional pero recomendado)

1. Ve a la sección **"Resources"** o **"Compute"**
2. Configura:
   - **Memoria:** `1 GB` (mínimo) o `2 GB` (recomendado)
   - **CPU:** `500m` (mínimo) o `1000m` (1 CPU completo, recomendado)
3. Si usas `northflank.yaml`, estos valores ya están configurados

---

## 🚀 Paso 8: Desplegar el servicio

1. Revisa toda la configuración
2. Haz clic en el botón **"Deploy"** o **"Create Service"** o **"Start Deployment"**
3. Espera a que Northflank:
   - Descargue la imagen de Docker
   - Cree el contenedor
   - Inicie el servicio
4. Esto puede tardar 2-5 minutos

---

## 🌐 Paso 9: Obtener la URL de tu servicio

1. Una vez que el servicio esté **"Running"** o **"Active"**, ve a la sección **"Domains"** o **"Networking"**
2. Northflank te habrá asignado una URL automáticamente, algo como:
   - `https://tu-proyecto-n8n-abc123.northflank.app`
   - O similar
3. **Copia esta URL completa**

---

## 🔄 Paso 10: Actualizar las variables de entorno con la URL real

1. Ve de nuevo a **"Environment Variables"**
2. **Edita** la variable `N8N_HOST`:
   - Cambia el valor temporal por la URL real que copiaste
   - Ejemplo: `https://tu-proyecto-n8n-abc123.northflank.app`
3. **Edita** la variable `WEBHOOK_URL`:
   - Cambia el valor temporal por la misma URL real
   - Ejemplo: `https://tu-proyecto-n8n-abc123.northflank.app`
4. Guarda los cambios
5. **Reinicia el servicio:**
   - Ve a la sección del servicio
   - Haz clic en **"Restart"** o **"Redeploy"**

---

## ✅ Paso 11: Verificar que todo funciona

1. Espera 1-2 minutos después del reinicio
2. Abre la URL de tu servicio en el navegador
3. Deberías ver la pantalla de inicio de sesión de n8n
4. Si es la primera vez, crea tu cuenta de administrador
5. ¡Listo! Tu n8n está funcionando en Northflank 🎉

---

## 📦 Paso 12: Importar datos existentes (OPCIONAL)

Si tienes datos en la carpeta `n8n_data/` local y quieres importarlos:

1. **Preparar los datos:**
   - Comprime la carpeta `n8n_data/` en un archivo ZIP
   - Asegúrate de tener un backup

2. **Subir los datos a Northflank:**
   - En Northflank, ve a tu servicio
   - Busca la opción **"Terminal"**, **"SSH"**, o **"Execute Command"**
   - Conecta al contenedor
   - O usa la opción de **"Upload Files"** si está disponible

3. **Copiar los archivos:**
   - Si usas terminal, descomprime el ZIP en `/home/node/.n8n`
   - Asegúrate de que los permisos sean correctos

4. **Reiniciar el servicio:**
   - Reinicia el servicio para que cargue los datos

---

## 🆘 Solución de Problemas

### El servicio no inicia
- ✅ Verifica que todas las variables de entorno estén configuradas
- ✅ Revisa los **"Logs"** en Northflank para ver errores
- ✅ Asegúrate de que el puerto 5678 esté configurado

### No puedo acceder a la URL
- ✅ Espera 2-3 minutos después del despliegue
- ✅ Verifica que el servicio esté en estado **"Running"**
- ✅ Revisa la configuración de dominios

### Los datos no se guardan
- ✅ Verifica que el volumen esté montado en `/home/node/.n8n`
- ✅ Comprueba que el volumen tenga espacio disponible
- ✅ Revisa los permisos del volumen

### Los webhooks no funcionan
- ✅ Asegúrate de que `WEBHOOK_URL` tenga la URL correcta
- ✅ Verifica que la URL use `https://` (no `http://`)
- ✅ Reinicia el servicio después de cambiar las variables

---

## 📝 Resumen de Variables de Entorno

Asegúrate de tener estas 5 variables configuradas:

| Variable | Valor Ejemplo | Descripción |
|----------|---------------|-------------|
| `N8N_BINARY_DATA_MODE` | `filesystem` | Modo de almacenamiento |
| `N8N_PROTOCOL` | `https` | Protocolo HTTP |
| `TZ` | `UTC` | Zona horaria |
| `N8N_HOST` | `https://tu-servicio.northflank.app` | URL de tu aplicación |
| `WEBHOOK_URL` | `https://tu-servicio.northflank.app` | URL para webhooks |

---

## 🎯 Checklist Final

Antes de considerar el despliegue completo, verifica:

- [ ] Servicio en estado "Running"
- [ ] Todas las variables de entorno configuradas
- [ ] Volumen persistente montado en `/home/node/.n8n`
- [ ] Puerto 5678 expuesto
- [ ] URL accesible en el navegador
- [ ] Puedes iniciar sesión en n8n
- [ ] Los datos se guardan correctamente

---

¡Felicitaciones! 🎉 Tu n8n está ahora desplegado en Northflank.

Si tienes alguna duda durante el proceso, revisa los logs en Northflank o consulta la [documentación oficial de Northflank](https://docs.northflank.com).

