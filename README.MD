# 🥕 Carrot - Setup Guide

App de chat en tiempo real con WebSockets y JWT. Stack: Spring Boot + Angular + nginx + SQLite.

---

## Requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Git
- Estar conectado a una red WiFi (para acceso LAN)

---

## 1. Clonar el repositorio

```bash
git clone https://github.com/garbi21/carrot-compose.git
cd carrot-compose
```

---

## 2. Configurar variables de entorno

Copiá el archivo de ejemplo y completá los valores:

```bash
cp .env.example .env
```

Luego editá el `.env`:

| Variable | Descripción | Cómo obtenerla |
|----------|-------------|----------------|
| `FRONT_URL` | URL del frontend con protocolo | Tu IP local: `https://192.168.1.X` |
| `JWT_SECRET` | Clave para firmar tokens JWT | Generá una con el comando de abajo |
| `MAIL_USERNAME` | Email de Gmail para envíos | Tu dirección de Gmail |
| `MAIL_PASSWORD` | Contraseña de aplicación de Gmail | Ver sección Gmail más abajo |
| `API_HOST` | Tu IP en la red local | Ejecutá `ipconfig` (Windows) o `ip a` (Linux) |

### Obtener tu IP local

**Windows:**
```bash
ipconfig
# Buscá "Dirección IPv4" bajo tu adaptador WiFi
# Ejemplo: 192.168.1.3
```

**Linux/Mac:**
```bash
ip a
# o
ifconfig
```

### Generar un JWT_SECRET seguro

```bash
# Opción 1: con OpenSSL
openssl rand -hex 32

# Opción 2: con Docker (si no tenés OpenSSL)
docker run --rm alpine/openssl rand -hex 32
```

### Configurar Gmail (App Password)

Gmail no permite usar tu contraseña directa. Necesitás crear una **contraseña de aplicación**:

1. Ir a [myaccount.google.com](https://myaccount.google.com)
2. Seguridad → Verificación en dos pasos (debe estar activada)
3. Seguridad → Contraseñas de aplicaciones
4. Seleccionar "Correo" y "Windows" → Generar
5. Copiar la clave de 16 caracteres (formato: `xxxx xxxx xxxx xxxx`)
6. Pegarla en `MAIL_PASSWORD` del `.env`

---

## 3. Generar certificado SSL (solo la primera vez)

La app usa HTTPS con un certificado autofirmado para funcionar en la red local.

```bash
# Crear carpeta para los certificados
mkdir certs

# Generar certificado (reemplazá con tu IP)
docker run --rm -v ${PWD}/certs:/certs alpine/openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /certs/key.pem \
  -out /certs/cert.pem \
  -subj "/CN=TU_IP_LOCAL" \
  -addext "subjectAltName=IP:TU_IP_LOCAL"
```

> ⚠️ Reemplazá `TU_IP_LOCAL` con tu IP real, por ejemplo `192.168.1.3`

El certificado es autofirmado, por lo que el browser mostrará una advertencia la primera vez. Es normal para uso en red local — simplemente aceptá continuar.

---

## 4. Levantar la aplicación

```bash
docker compose up -d
```

La primera vez descarga las imágenes, puede tardar unos minutos.

### Verificar que todo esté corriendo

```bash
docker compose ps
```

Deberías ver ambos servicios con estado `running`.

---

## 5. Acceder a la app

| Desde | URL |
|-------|-----|
| Tu máquina | `https://localhost` o `https://TU_IP_LOCAL` |
| Otros en tu WiFi | `https://TU_IP_LOCAL` |

> Los demás dispositivos en tu red pueden acceder con tu IP. No necesitan instalar nada.

---

## Comandos útiles

```bash
# Ver logs en tiempo real
docker compose logs -f

# Ver logs de un servicio específico
docker compose logs -f backend
docker compose logs -f frontend

# Detener todo
docker compose down

# Detener y eliminar datos (base de datos incluida)
docker compose down -v

# Reiniciar un servicio
docker compose restart backend
```

---

## Estructura de archivos

```
carrot-compose/
├── docker-compose.yml   # Configuración de servicios
├── .env                 # Variables privadas (NO subir a GitHub)
├── .env.example         # Plantilla de variables (sí subir a GitHub)
├── .gitignore           # Excluye .env y certs/
└── certs/               # Certificados SSL (NO subir a GitHub)
    ├── cert.pem
    └── key.pem
```

---

## Seguridad

- El `.env` y la carpeta `certs/` están excluidos del repositorio via `.gitignore`
- El backend **no está expuesto** a la red, solo nginx puede acceder a él
- Todo el tráfico va por HTTPS
- La app solo es accesible dentro de tu red local (LAN/WiFi)