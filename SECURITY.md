# Guía de Seguridad - IG Post Generator

## Resumen

Este documento describe las mejores prácticas de seguridad para el proyecto IG Post Generator, enfocándose en la protección de credenciales y datos sensibles.

## Datos Sensibles Eliminados

Se han sanitizado los siguientes datos del repositorio:

### ✅ Instagram Business Account ID

**Antes** (hardcodeado):
```json
"node": "17841465854835981"
```

**Después** (usando variable de entorno):
```json
"node": "={{ $env.INSTAGRAM_BUSINESS_ACCOUNT_ID }}"
```

**Archivos modificados:**
- `IG_POST.json` - Nodo "Crear Contenedor" (línea 124)
- `IG_POST.json` - Nodo "Facebook Graph Publish" (línea 172)
- `README.md` - Ejemplos de configuración

## Archivos de Configuración

### `.env.example`

Plantilla con todas las variables de entorno necesarias. **Este archivo SÍ debe estar en el repositorio** como referencia.

Variables incluidas:
- `INSTAGRAM_ACCESS_TOKEN`
- `INSTAGRAM_BUSINESS_ACCOUNT_ID`
- `ANTHROPIC_API_KEY`
- `OPENAI_API_KEY`
- `TIMEZONE` (opcional)
- `LANGUAGE` (opcional)
- `PROJECT_NAME` (opcional)
- `PROJECT_URL` (opcional)

### `.env`

Archivo con credenciales reales. **Este archivo NO debe estar en el repositorio** (incluido en `.gitignore`).

Para crear tu archivo `.env`:

```bash
cp .env.example .env
# Editar .env con tus credenciales reales
```

### `.gitignore`

Previene que archivos sensibles se suban al repositorio:

```gitignore
# Variables de entorno
.env
.env.local
.env.*.local

# Credenciales
config.json
credentials.json
secrets.json
```

## Configuración en n8n

### Variables de Entorno

1. Abrir n8n
2. Ir a **Settings** → **Environments** → **Variables**
3. Añadir cada variable:

| Variable | Descripción | Cómo obtenerla |
|----------|-------------|----------------|
| `INSTAGRAM_ACCESS_TOKEN` | Token de Facebook Graph API | [Facebook Developers](https://developers.facebook.com/tools/explorer/) |
| `INSTAGRAM_BUSINESS_ACCOUNT_ID` | ID de cuenta IG Business | Ver sección "Obtener IDs" |
| `ANTHROPIC_API_KEY` | API Key de Claude | [Anthropic Console](https://console.anthropic.com/settings/keys) |
| `OPENAI_API_KEY` | API Key de OpenAI | [OpenAI Platform](https://platform.openai.com/api-keys) |

### Obtener Instagram Business Account ID

**Opción 1: Graph API Explorer**

1. Ir a [Graph API Explorer](https://developers.facebook.com/tools/explorer/)
2. Seleccionar tu App y generar Access Token con permisos
3. Ejecutar query:
   ```
   GET /me/accounts?fields=instagram_business_account
   ```
4. Copiar el ID del campo `instagram_business_account.id`

**Opción 2: cURL**

```bash
curl -X GET \
  "https://graph.facebook.com/v23.0/me/accounts?fields=instagram_business_account&access_token=YOUR_ACCESS_TOKEN"
```

**Opción 3: n8n HTTP Request Node**

```json
{
  "method": "GET",
  "url": "https://graph.facebook.com/v23.0/me/accounts",
  "qs": {
    "fields": "instagram_business_account",
    "access_token": "={{ $env.INSTAGRAM_ACCESS_TOKEN }}"
  }
}
```

## Permisos de Facebook App

Tu Facebook App debe tener estos permisos:

- ✅ `instagram_basic` - Leer información básica de Instagram
- ✅ `instagram_content_publish` - Publicar contenido en Instagram
- ✅ `pages_read_engagement` - Leer engagement de páginas
- ✅ `pages_show_list` - Listar páginas asociadas

## Tokens de Acceso

### Tipos de Tokens

| Tipo | Duración | Uso |
|------|----------|-----|
| Short-lived | 1 hora | Testing inicial |
| Long-lived | 60 días | Desarrollo |
| Never-expire | Indefinido | Producción (recomendado) |

### Generar Token de Larga Duración

```bash
curl -X GET \
  "https://graph.facebook.com/v23.0/oauth/access_token?grant_type=fb_exchange_token&client_id=YOUR_APP_ID&client_secret=YOUR_APP_SECRET&fb_exchange_token=YOUR_SHORT_LIVED_TOKEN"
```

### Renovación de Tokens

**Recomendación**: Rotar tokens cada 60-90 días, incluso si no han expirado.

**Proceso**:
1. Generar nuevo token
2. Actualizar variable de entorno en n8n
3. Probar con ejecución manual del workflow
4. Revocar token antiguo en Facebook Developers

## Auditoría y Monitoreo

### Checklist de Seguridad Mensual

- [ ] Verificar que `.env` no está en Git
- [ ] Revisar logs de acceso en Facebook Developer Console
- [ ] Revisar logs de uso en Anthropic Console
- [ ] Revisar logs de uso en OpenAI Platform
- [ ] Verificar permisos de la Facebook App
- [ ] Revisar ejecuciones del workflow en n8n
- [ ] Comprobar que no hay credenciales en logs

### Logs Seguros en n8n

Evitar logging de datos sensibles:

```javascript
// ❌ MAL - No hacer esto
console.log('Token:', process.env.INSTAGRAM_ACCESS_TOKEN);

// ✅ BIEN - Hacer esto
console.log('Token configurado:', !!process.env.INSTAGRAM_ACCESS_TOKEN);
```

### Alertas Recomendadas

Configurar alertas en:

1. **Facebook Business Suite**
   - Uso inusual de API
   - Intentos de acceso fallidos
   - Cambios en permisos

2. **OpenAI**
   - Límite de gastos alcanzado
   - Uso anómalo de API

3. **Anthropic**
   - Límite de tokens excedido
   - Patrones de uso inusuales

## Respuesta a Incidentes

### Si una credencial se compromete

1. **Acción Inmediata**
   - Revocar token/key comprometida inmediatamente
   - Generar nueva credencial
   - Actualizar en n8n

2. **Investigación**
   - Revisar logs de uso
   - Identificar posibles abusos
   - Verificar posts publicados

3. **Prevención**
   - Cambiar todas las credenciales relacionadas
   - Revisar permisos de acceso
   - Actualizar políticas de seguridad

### Contactos de Emergencia

- **Facebook Support**: [Business Help Center](https://www.facebook.com/business/help)
- **OpenAI Support**: support@openai.com
- **Anthropic Support**: support@anthropic.com

## Mejores Prácticas

### ✅ DO - Hacer

- Usar variables de entorno para todas las credenciales
- Mantener `.env` en `.gitignore`
- Rotar credenciales regularmente
- Usar tokens de larga duración en producción
- Monitorear uso de APIs
- Mantener logs de auditoría
- Usar permisos mínimos necesarios
- Documentar cambios de credenciales

### ❌ DON'T - No hacer

- Hardcodear credenciales en código
- Compartir tokens en mensajes/emails
- Usar tokens de desarrollo en producción
- Dejar credenciales en logs
- Compartir archivo `.env`
- Hacer commit de `credentials.json`
- Usar la misma credencial en múltiples ambientes
- Ignorar alertas de seguridad

## Compliance y Regulaciones

### GDPR / Protección de Datos

- No almacenar datos personales sin consentimiento
- Implementar derecho al olvido
- Mantener logs de procesamiento

### Facebook Platform Policies

- Cumplir con [Facebook Platform Terms](https://developers.facebook.com/terms)
- Respetar límites de rate limiting
- No usar datos para otros propósitos

### Instagram API Terms

- Solo publicar contenido apropiado
- Respetar derechos de autor
- No spam ni contenido engañoso

## Recursos Adicionales

- [Facebook Security Best Practices](https://developers.facebook.com/docs/security)
- [n8n Security](https://docs.n8n.io/hosting/security/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

---

**Última actualización**: Octubre 2024
**Versión**: 1.0
**Responsable**: Equipo de Desarrollo
