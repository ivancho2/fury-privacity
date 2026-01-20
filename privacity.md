# Política de Privacidad - Meli Fury Extension

**Última actualización:** 18 de enero de 2026  
**Versión:** 1.0.0

## Introducción

Meli Fury Extension ("la Extensión") es una herramienta de productividad para desarrolladores de Mercado Libre que trabajan con la plataforma Fury. Esta política de privacidad describe cómo la Extensión maneja la información del usuario.

## Información que Recopilamos

### Información de Autenticación
- **Token de Sesión:** La Extensión lee el token de autenticación (X-Tiger-Token) de las cookies de `web.furycloud.io` para autenticar las peticiones a las APIs de Fury.
- **No almacenamos credenciales:** El token se lee en tiempo de ejecución y no se almacena permanentemente.

### Preferencias del Usuario
- **Selección de equipos:** Guardamos qué equipos has seleccionado para mostrar.
- **Configuraciones de visualización:** Período de tiempo seleccionado para gráficos (7 días, 14 días, 30 días, 3 meses).
- **Estado de la interfaz:** Preferencias de visualización y filtros aplicados.

### Datos Técnicos
- **Información de aplicaciones:** Nombres de apps, proyectos y equipos obtenidos de las APIs de Fury.
- **Métricas:** Datos de mantenibilidad y costos de infraestructura proporcionados por Fury.

## Cómo Usamos la Información

La información recopilada se utiliza exclusivamente para:

1. **Autenticación:** Usar tu sesión existente de Fury para acceder a las APIs.
2. **Personalización:** Recordar tus preferencias entre sesiones.
3. **Funcionalidad:** Mostrar información relevante de tus aplicaciones, equipos y proyectos.

### Almacenamiento Local
- Todos los datos se almacenan localmente en tu navegador usando `chrome.storage.local`.
- **No enviamos datos a servidores externos** excepto:
  - APIs oficiales de Fury (`web.furycloud.io`)

### Duración del Almacenamiento
- Los datos persisten hasta que:
  - Desinstalas la Extensión
  - Limpias los datos de la Extensión manualmente
  - Limpias los datos del navegador

## Compartir Información

**No compartimos, vendemos ni transferimos tu información personal a terceros.**

Las únicas comunicaciones externas son:
- **APIs de Fury:** Para obtener datos de aplicaciones, mantenibilidad y costos (usando tu autenticación existente).

## Seguridad

Implementamos medidas de seguridad para proteger tu información:

- ✅ Todas las comunicaciones usan HTTPS
- ✅ No almacenamos contraseñas ni credenciales
- ✅ Usamos tu sesión existente de Fury
- ✅ Los datos se almacenan solo localmente en tu navegador
- ✅ No hay servidores intermediarios

## Permisos de la Extensión

La Extensión solicita los siguientes permisos:

| Permiso | Propósito |
|---------|-----------|
| `storage` | Guardar preferencias del usuario localmente |
| `activeTab` | Detectar páginas de Fury para funcionalidades contextuales |
| `scripting` | Inyectar scripts para interacción con páginas de Fury |
| `cookies` | Leer token de autenticación de Fury |
| `https://web.furycloud.io/*` | Acceder a las APIs de Fury |
| `contextMenus` | Crear menú contextual para acceso rápido |

## Tus Derechos

Tienes derecho a:

- ✅ **Acceder** a los datos almacenados (visibles en `chrome://extensions`)
- ✅ **Eliminar** tus datos (desinstalando la Extensión o limpiando datos)
- ✅ **Controlar** qué equipos y datos visualizas
- ✅ **Desactivar** funcionalidades opcionales (como análisis con IA)

## Cambios en la Política

Podemos actualizar esta política ocasionalmente. Los cambios se notificarán mediante:
- Actualización de la fecha "Última actualización"
- Notas de la versión en actualizaciones de la Extensión

## Cumplimiento

Esta Extensión cumple con:
- Políticas de Chrome Web Store
- Mejores prácticas de privacidad para extensiones de navegador
- Políticas internas de Mercado Libre

## Código Abierto

El código fuente de esta Extensión está disponible para revisión, lo que permite verificar cómo se maneja la información.

## Contacto

Para preguntas, inquietudes o solicitudes relacionadas con privacidad:

**Desarrollador:** Jorge Niño  
**Email:** jorge.nino@mercadolibre.com  
**Organización:** Mercado Libre

## Limitación de Responsabilidad

Esta Extensión se proporciona "tal cual" sin garantías. El uso de la Extensión es bajo tu propio riesgo. No somos responsables por:
- Pérdida de datos
- Interrupciones del servicio
- Cambios en las APIs de Fury

## Aceptación

Al instalar y usar Meli Fury Extension, aceptas esta Política de Privacidad.

---

**Última revisión:** 18 de enero de 2026  
**Versión de la Extensión:** 1.0.0
