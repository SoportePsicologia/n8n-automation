# Guía de Despliegue en Northflank

Esta guía te ayudará a desplegar tu proyecto n8n en Northflank.

## Requisitos Previos

1. Cuenta en [Northflank](https://northflank.com)
2. CLI de Northflank instalado (opcional, puedes usar la interfaz web)

## Pasos para el Despliegue

### 1. Preparar Variables de Entorno

Necesitas configurar las siguientes variables de entorno en Northflank:

- **N8N_HOST**: URL de tu aplicación (Northflank la proporcionará después del despliegue)
- **WEBHOOK_URL**: URL para webhooks (generalmente la misma que N8N_HOST)
- **TZ**: Zona horaria (ej: `UTC`, `America/Mexico_City`, `Europe/Madrid`)

### 2. Desplegar desde la Interfaz Web de Northflank

1. Inicia sesión en [Northflank](https://northflank.com)
2. Crea un nuevo proyecto
3. Selecciona "Deploy from Git" o "Deploy from Dockerfile"
4. Conecta tu repositorio Git (si usas Git) o sube los archivos
5. Configura las variables de entorno en la sección "Environment Variables"
6. Asegúrate de que el puerto esté configurado como **5678**
7. Configura un volumen persistente para `/home/node/.n8n` (mínimo 10GB recomendado)
8. Inicia el despliegue

### 3. Desplegar usando CLI de Northflank

```bash
# Instalar CLI de Northflank
npm install -g @northflank/cli

# Iniciar sesión
northflank login

# Crear un nuevo servicio
northflank service create --name n8n --image n8nio/n8n:1.108.2

# Configurar variables de entorno
northflank service env set N8N_HOST="https://tu-proyecto.northflank.app"
northflank service env set WEBHOOK_URL="https://tu-proyecto.northflank.app"
northflank service env set TZ="UTC"

# Configurar volumen persistente
northflank volume create --name n8n-data --size 10Gi
northflank service volume mount n8n-data:/home/node/.n8n

# Configurar puerto
northflank service port add --port 5678 --protocol http

# Desplegar
northflank service deploy
```

### 4. Configurar el Dominio

1. En el panel de Northflank, ve a "Domains"
2. Asigna un dominio a tu servicio
3. Actualiza las variables de entorno `N8N_HOST` y `WEBHOOK_URL` con el nuevo dominio
4. Reinicia el servicio

### 5. Importar Datos Existentes (Opcional)

Si tienes datos existentes en `n8n_data/`:

1. Crea un backup de tu carpeta `n8n_data/`
2. En Northflank, conecta al contenedor usando SSH o terminal
3. Sube los archivos al volumen persistente `/home/node/.n8n`
4. Reinicia el servicio

## Configuración Recomendada

- **Memoria**: Mínimo 1GB (2GB recomendado para producción)
- **CPU**: Mínimo 500m (1 CPU completo recomendado)
- **Volumen**: Mínimo 10GB (aumenta según tus necesidades)
- **Health Check**: Configurado en `northflank.yaml`

## Notas Importantes

- El volumen persistente es esencial para mantener tus workflows y configuraciones
- Asegúrate de que `N8N_HOST` y `WEBHOOK_URL` apunten a tu dominio real en Northflank

## Solución de Problemas

### El servicio no inicia
- Verifica que todas las variables de entorno estén configuradas
- Revisa los logs en el panel de Northflank

### No se guardan los datos
- Verifica que el volumen esté montado correctamente en `/home/node/.n8n`
- Comprueba los permisos del volumen

### Los webhooks no funcionan
- Asegúrate de que `WEBHOOK_URL` esté configurado correctamente
- Verifica que el dominio esté correctamente configurado en Northflank

## Soporte

Para más información sobre Northflank, consulta la [documentación oficial](https://docs.northflank.com).

