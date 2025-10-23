# IG Post Generator - Automatización de Contenido para Instagram

Sistema de generación automática de contenido para Instagram utilizando IA (Claude + DALL-E) en n8n.

## Descripción

Este workflow de n8n automatiza completamente el proceso de creación y publicación de contenido en Instagram, desde la generación de ideas hasta la publicación final, utilizando inteligencia artificial de última generación.

## Características Principales

- **Generación Automática de Ideas**: Sistema inteligente que considera contexto temporal, estacional y cultural
- **Creación de Contenido con IA**: Utiliza Claude 3.5 Sonnet para generar captions optimizados
- **Generación de Imágenes**: DALL-E 3 crea imágenes fotorrealistas basadas en el contexto
- **Publicación Automatizada**: Publica directamente en Instagram usando Facebook Graph API
- **Analytics Predictivos**: Calcula engagement esperado y quality score
- **Directrices Éticas**: Protección de identidad y contenido responsable
- **Programación Flexible**: Configuración con cron para publicaciones automáticas

## Arquitectura del Workflow

```
┌─────────────────────┐
│  Schedule Trigger   │  → Cron: 10:25 AM y 5:27 PM diario
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Generate Content    │  → Genera ideas con contexto temporal/cultural
│      Ideas          │     + Selección de tema, audiencia, plataforma
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│     Claude 3.5      │  → Crea caption + hashtags + sugerencias
│      Sonnet         │     + Considera ética y tono de marca
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    DALL-E 3         │  → Genera imagen fotorrealista
│  (OpenAI Image)     │     + Estilo documental natural
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Full Content      │  → Procesa y estructura todo
│    Processor        │     + Analytics + Quality Score
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Crear Contenedor    │  → FB Graph API: Crea media container
│   (IG Container)    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│       Wait          │  → Pausa para procesamiento de imagen
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Publish to IG      │  → Publica el post final
└─────────────────────┘
```

## Requisitos Previos

### 1. Software y Plataformas

- [n8n](https://n8n.io/) (self-hosted o cloud)
- Cuenta de Instagram Business
- Cuenta de Facebook Developer
- API Key de [Anthropic](https://www.anthropic.com/) (Claude)
- API Key de [OpenAI](https://platform.openai.com/) (DALL-E)

### 2. Configuración de Instagram

1. Convertir cuenta de Instagram a **Business Account**
2. Conectar cuenta de Instagram a una **Página de Facebook**
3. Crear una **App de Facebook** en [Facebook Developers](https://developers.facebook.com/)
4. Obtener permisos necesarios:
   - `instagram_basic`
   - `instagram_content_publish`
   - `pages_read_engagement`
   - `pages_show_list`

### 3. Variables de Entorno

Este proyecto requiere configurar variables de entorno en n8n:

1. **Copiar el archivo de ejemplo**:
   ```bash
   cp .env.example .env
   ```

2. **Editar `.env` con tus credenciales reales**

3. **Configurar en n8n**:
   - Ir a **Settings** → **Environment Variables**
   - Añadir cada variable del archivo `.env`

Variables requeridas:

```env
# Instagram/Facebook
INSTAGRAM_ACCESS_TOKEN=tu_token_aqui
INSTAGRAM_BUSINESS_ACCOUNT_ID=tu_instagram_business_id_aqui

# Anthropic (Claude)
ANTHROPIC_API_KEY=tu_api_key_aqui

# OpenAI (DALL-E)
OPENAI_API_KEY=tu_api_key_aqui
```

**⚠️ IMPORTANTE**: El archivo `.env` está en `.gitignore` y NO debe hacerse commit al repositorio.

## Instalación

### Opción 1: Importar Workflow

1. Abrir n8n
2. Ir a **Workflows** → **Import from File**
3. Seleccionar `IG_POST.json`
4. Configurar credenciales (ver sección siguiente)

### Opción 2: Crear desde Cero

1. Copiar el contenido de `IG_POST.json`
2. En n8n: **Workflows** → **Add Workflow** → **Import from JSON**
3. Pegar el contenido y confirmar

## Configuración

### 1. Credenciales en n8n

Configurar las siguientes credenciales en n8n:

#### Anthropic API
- Nombre: `Anthropic account`
- API Key: Tu clave de Anthropic

#### OpenAI API
- Nombre: `OpenAi account`
- API Key: Tu clave de OpenAI

#### Facebook Graph API
- Nombre: `Facebook Graph Full Token`
- Access Token: Token de larga duración de Facebook
- Configurar en el nodo con el ID de tu cuenta de Instagram Business

### 2. Personalizar Generador de Ideas

Editar el nodo **"Generate Content Ideas"** y modificar la sección de configuración personalizable:

```javascript
const CONFIG = {
  project_name: 'TU_PROYECTO',              // ← CAMBIAR
  project_url: 'https://tuproyecto.com',    // ← CAMBIAR
  project_mission: 'Tu misión específica',   // ← CAMBIAR
  time_zone: 'America/Mexico_City',          // ← CAMBIAR según zona
  language: 'es-MX',                         // ← CAMBIAR: es-ES, en-US, etc.
  country: 'México',                         // ← CAMBIAR

  brand_voice: {
    tone: 'auténtico, cercano, transparente',
    values: 'respetuoso, inspirador, empoderador',
    style: 'inclusivo, accesible, genuino'
  }
};
```

### 3. Definir Audiencias

```javascript
const audiences = [
  {
    type: 'audiencia_principal',
    name: 'Nombre descriptivo',
    description: 'Descripción de esta audiencia',
    tone: 'respetuoso, profesional',
    focus_areas: ['área_1', 'área_2', 'área_3']
  }
  // Añadir más audiencias
];
```

### 4. Crear Temas de Contenido

```javascript
const contentThemes = [
  {
    type: 'tema_tipo_1',
    title: 'Título del tema',
    description: 'Descripción general del tema',
    focus: ['aspecto_1', 'aspecto_2', 'aspecto_3'],
    mood: ['inspirador', 'emotivo', 'motivacional'],
    cta: ['llamada_accion_1', 'llamada_accion_2'],
    special_notes: 'Notas especiales',
    best_platforms: ['Instagram', 'Facebook']
  }
  // Añadir más temas
];
```

### 5. Verificar Variables de Entorno en el Workflow

Los nodos **"Crear Contenedor"** y **"Facebook Graph Publish"** ya están configurados para usar variables de entorno:

```json
"node": "={{ $env.INSTAGRAM_BUSINESS_ACCOUNT_ID }}"
```

Solo necesitas asegurarte de que la variable esté definida en **Settings** → **Environment Variables** de n8n.

### 6. Configurar Horarios de Publicación

Editar el nodo **"Schedule Trigger"**:

```json
"cronExpression": "25 10 * * *"  // 10:25 AM diario
"cronExpression": "27 17 * * *"  // 5:27 PM diario
```

## Uso

### Activar el Workflow

1. Abrir el workflow en n8n
2. Click en **Active** (toggle en la esquina superior derecha)
3. El workflow se ejecutará automáticamente según el schedule configurado

### Ejecución Manual

1. Abrir el workflow
2. Click en **Execute Workflow**
3. Revisar resultados en cada nodo

### Monitoreo

El workflow incluye logging detallado en la consola:

```
═══════════════════════════════════════════════════════════
🎨 POST GENERADO Y PROCESADO EXITOSAMENTE
═══════════════════════════════════════════════════════════
📝 Caption: 245 caracteres (180 sin hashtags)
🔤 Hashtags: 10
😊 Emojis: 3
🖼️ Imagen: DALLE3
🎯 Tema: beneficiarios_transformacion
📊 Engagement predicho: 92% (high)
⭐ Quality Score: 85/100
⏰ Estado publicación: OPTIMAL
✅ Listo para Instagram: SÍ
═══════════════════════════════════════════════════════════
```

## Estructura de Datos

### Output del Generador de Ideas

```json
{
  "prompt_completo": "...",
  "metadata": {
    "content_id": "YP123456",
    "platform": "Instagram",
    "theme_type": "inspirador",
    "mood": "esperanzador",
    "season": "invierno",
    "day_of_week": "martes"
  },
  "prompt_structure": { /* estructura completa */ }
}
```

### Output de Claude

```
[TEXTO DEL POST]
Caption optimizado con estructura y CTA

[HASHTAGS]
#Hashtag1 #Hashtag2 #Hashtag3...

[SUGERENCIA VISUAL]
Descripción de la imagen recomendada

[MEJOR HORA DE PUBLICACIÓN]
Hora recomendada + justificación
```

### Output del Procesador Final

```json
{
  "final_caption": "Caption completo con hashtags",
  "image_url": "https://...",
  "post_metadata": {
    "content_id": "YP123456",
    "quality_score": 85,
    "caption_length": 245,
    "hashtags_count": 10
  },
  "analytics_data": {
    "expected_engagement": {
      "predicted_score": 92,
      "confidence": "high",
      "category": "viral_potential"
    },
    "optimal_posting": {
      "status": "optimal",
      "recommendation": "🟢 MOMENTO IDEAL"
    }
  },
  "ready_for_instagram": true
}
```

## Seguridad y Mejores Prácticas

### Gestión de Credenciales

✅ **Usar variables de entorno** - NUNCA hardcodear credenciales
✅ **Archivo `.env` en `.gitignore`** - Previene commits accidentales
✅ **Tokens de larga duración** - Para producción, generar tokens que no expiren rápido
✅ **Rotación de credenciales** - Rotar tokens cada 60-90 días
✅ **Permisos mínimos** - Solo otorgar los permisos necesarios

### Cómo Obtener el Instagram Business Account ID

```bash
# Usando Graph API Explorer (https://developers.facebook.com/tools/explorer/)
GET /me/accounts?fields=instagram_business_account

# O usando curl
curl -X GET "https://graph.facebook.com/v23.0/me/accounts?fields=instagram_business_account&access_token=YOUR_TOKEN"
```

### Auditoría y Monitoreo

- Revisar logs de n8n regularmente
- Monitorear uso de APIs (costos)
- Verificar posts publicados vs. programados
- Analizar engagement real vs. predicho

## Directrices Éticas

El sistema incluye salvaguardas éticas integradas:

- **Protección de Identidad**: Nunca muestra rostros identificables de personas vulnerables
- **Respeto y Dignidad**: Todo contenido preserva la dignidad humana
- **Autenticidad**: Imágenes realistas, no artificiales
- **Transparencia**: Marca contenido generado por IA
- **Revisión Manual**: Flag automático para contenido sensible

## Analytics y Optimización

### Predicción de Engagement

El sistema calcula el engagement esperado basado en:

- Tipo de tema (base score)
- Mood del contenido
- Optimización de hashtags (10-12 ideal)
- Longitud del caption (120-400 caracteres óptimo)

### Quality Score

Evaluación automática de 0-100 considerando:

- **Caption Quality** (30 puntos): longitud, hashtags, estructura
- **Image Quality** (20 puntos): fuente y calidad de imagen
- **Metadata Quality** (20 puntos): contexto y targeting
- **Content Optimization** (30 puntos): emojis, párrafos, formato

### Horarios Óptimos

El sistema recomienda horarios basados en:

- **Días laborables**: 12-14hrs (lunch break), 19-21hrs (post-work)
- **Fines de semana**: 10-14hrs (brunch), 19-21hrs (evening)

## Troubleshooting

### Error: "Image failed to upload"

```
Solución:
1. Verificar que la URL de DALL-E es accesible
2. Aumentar tiempo en el nodo "Wait"
3. Revisar permisos de Instagram Business Account
```

### Error: "Invalid access token"

```
Solución:
1. Regenerar token de Facebook
2. Verificar que el token no ha expirado
3. Confirmar permisos: instagram_content_publish
```

### Error: "Caption too long"

```
Solución:
1. Instagram límite: 2,200 caracteres
2. El sistema ya optimiza, pero verificar configuración
3. Reducir número de hashtags si es necesario
```

### Contenido requiere revisión

```
Cuando aparece: "⚠️ CONTENIDO SENSIBLE - Requiere revisión ética"

Acción:
1. Revisar el campo "parsed_sections" en Full Content
2. Verificar que no hay rostros identificables
3. Confirmar que el tono es apropiado
4. Publicar manualmente si es necesario
```

## Costos Estimados

### Por Ejecución

- **Claude 3.5 Sonnet**: ~$0.03 - $0.08 (prompt largo)
- **DALL-E 3 Standard**: $0.040 (1024x1024)
- **Total por post**: ~$0.07 - $0.12

### Mensual (2 posts/día)

- **60 posts/mes**: ~$4.20 - $7.20
- **Facebook Graph API**: Gratis (dentro de límites)

## Mantenimiento

### Actualización de Temas

Revisar y actualizar `contentThemes` cada:
- Cambio de estación
- Nuevas campañas
- Feedback de audiencia

### Optimización de Hashtags

Analizar performance y actualizar lista en `yoloPichoHashtags`:
- Mensualmente
- Basado en analytics de Instagram

### Revisión de Engagement Real vs. Predicho

Comparar predicciones con resultados reales para calibrar:
- Factores de scoring
- Ajustes por tipo de tema
- Optimización de horarios

## Roadmap

- [ ] Soporte para Reels (video)
- [ ] Integración con analytics de Instagram
- [ ] A/B testing automático de hashtags
- [ ] Generación de carruseles (múltiples imágenes)
- [ ] Respuestas automáticas a comentarios
- [ ] Integración con otras plataformas (TikTok, LinkedIn)

## Contribuciones

Este proyecto es de uso interno, pero si tienes sugerencias:

1. Documenta el caso de uso
2. Propón mejoras en la configuración
3. Comparte resultados de optimización

## Licencia

Uso interno - Todos los derechos reservados

## Contacto y Soporte

Para soporte técnico o consultas:
- Revisar logs de n8n
- Verificar configuración de credenciales
- Consultar documentación de [Facebook Graph API](https://developers.facebook.com/docs/instagram-api)

---

**Versión**: 1.0
**Última actualización**: Octubre 2024
**Generado con**: Claude 3.5 Sonnet + DALL-E 3 + n8n
