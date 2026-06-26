# Proyecto Nube Sólida — Diseño Conceptual de Arquitectura en la Nube

**Módulo 3 — Fundamentos de la Arquitectura Cloud**
**Bootcamp:** Arquitectura Cloud — Alkemy

---

## Contexto del proyecto

El área de Infraestructura y Seguridad de una empresa de tecnología atraviesa un proceso de migración hacia la nube. Las soluciones actuales presentan problemas de escalabilidad, costos elevados y baja resiliencia ante fallos. Se solicita un diseño conceptual de arquitectura cloud basado en el modelo cliente-servidor, con selección justificada de modelos de servicio e implementación, y que incorpore atributos de calidad como seguridad, escalabilidad y resiliencia.

Para darle un caso concreto al ejercicio, se toma como base una **plataforma de gestión de negocio** (tipo ERP/portal de clientes) que actualmente corre on-premise sobre servidores propios, con una capa cliente (aplicación web) y una capa servidor (API, base de datos, almacenamiento de archivos y envío de notificaciones). Sobre esta plataforma se aplican los conceptos de cada lección.

---

## Lección 1 — Fundamentos de la computación en la nube

### Qué es la computación en la nube

La computación en la nube es un modelo de provisión de recursos informáticos (cómputo, almacenamiento, redes, bases de datos) a través de internet, bajo demanda, sin que el cliente tenga que poseer ni administrar directamente la infraestructura física.

### Características principales

| Característica | Descripción |
|---|---|
| **Autoservicio bajo demanda** | El usuario aprovisiona recursos (servidores, storage) sin intervención humana del proveedor. |
| **Acceso amplio por red** | Los servicios están disponibles desde cualquier dispositivo con conexión a internet. |
| **Pool de recursos** | El proveedor sirve a múltiples clientes (multi-tenant) desde una infraestructura compartida, asignando recursos dinámicamente. |
| **Elasticidad rápida** | Los recursos se escalan hacia arriba o hacia abajo según la demanda, casi en tiempo real. |
| **Servicio medido** | El consumo se mide y se cobra por uso (pago por uso), con visibilidad de costos. |

### Beneficios frente al modelo on-premise

- **Reducción de costos de capital (CAPEX → OPEX):** ya no se compran servidores propios, se paga solo por lo que se consume.
- **Escalabilidad:** capacidad de crecer o reducir recursos según picos de demanda (por ejemplo, cierre de mes contable).
- **Alta disponibilidad:** los proveedores cloud ofrecen múltiples zonas de disponibilidad y regiones.
- **Mantenimiento delegado:** el proveedor se encarga del hardware, parches de infraestructura y parte de la seguridad física.
- **Velocidad de despliegue:** nuevos entornos se crean en minutos en lugar de semanas.

### Modelos de despliegue (vista general)

| Modelo | Resumen |
|---|---|
| **Pública** | Infraestructura compartida entre múltiples organizaciones, administrada por un proveedor externo (AWS, Azure, GCP). |
| **Privada** | Infraestructura dedicada a una sola organización, propia o gestionada por un tercero. |
| **Híbrida** | Combinación de infraestructura propia/privada con recursos públicos, integrados entre sí. |

> Este análisis es la base para decidir, en la Lección 3, qué modelo de implementación conviene a la plataforma de negocio descrita en el contexto.

---

## Lección 2 — Modelos de servicio en la nube

### Los cuatro modelos

| Modelo | Qué administra el proveedor | Qué administra el cliente | Ejemplo típico |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | Hardware, virtualización, red, almacenamiento | Sistema operativo, runtime, aplicaciones, datos | Máquinas virtuales, discos, redes virtuales |
| **PaaS** (Platform as a Service) | Infraestructura + sistema operativo + runtime | Código de la aplicación y los datos | Servicios de aplicaciones web administradas, bases de datos gestionadas |
| **SaaS** (Software as a Service) | Todo el stack, incluida la aplicación | Configuración de uso y datos propios | Correo corporativo, CRM, herramientas de identidad |
| **FaaS** (Function as a Service / Serverless) | Infraestructura, runtime y escalado automático por evento | Solo la lógica de la función | Procesamiento de eventos, tareas cortas y asíncronas |

### Asignación de modelo de servicio por componente

Tomando la plataforma de negocio del contexto, dividida en capa cliente y capa servidor:

| Componente | Capa | Modelo de servicio asignado | Justificación |
|---|---|---|---|
| Aplicación web (SPA) | Cliente | **PaaS** (hosting de sitios estáticos/SPA) | No requiere administrar servidores; el proveedor gestiona build, CDN y certificados, dejando foco solo en el código del frontend. |
| API / lógica de negocio | Servidor | **PaaS** (plataforma de aplicaciones administrada, contenedores gestionados) | Se necesita correr código propio de negocio sin gestionar sistema operativo ni parches, manteniendo control sobre el runtime y las dependencias. |
| Base de datos relacional | Servidor | **PaaS** (base de datos administrada) | Backups, replicación y parches gestionados por el proveedor; el equipo solo administra esquema y consultas. |
| Almacenamiento de archivos (adjuntos, reportes) | Servidor | **IaaS** (almacenamiento de objetos) | Es un recurso de infraestructura básico (storage), de bajo nivel, que se consume directamente sin capa de plataforma encima. |
| Autenticación e identidad de usuarios | Servidor | **SaaS** (proveedor de identidad externo) | La autenticación es una capacidad estándar (login, MFA, recuperación de clave); no aporta valor diferencial desarrollarla desde cero. |
| Envío de notificaciones (correo, eventos asíncronos) | Servidor | **FaaS** | Es lógica puntual, disparada por eventos (ej. "se generó un reporte" → enviar correo), de ejecución corta y esporádica: ideal para funciones serverless que escalan a cero entre eventos. |

> Cada decisión prioriza dejar en manos del proveedor todo lo que no es diferenciador para el negocio (infraestructura, parches, identidad estándar), reservando el control propio para el código de negocio (API) y los datos.

---

## Lección 3 — Modelo de implementación en la nube

### Comparación de modelos de implementación

| Modelo | Ventajas | Desventajas | Caso de uso típico |
|---|---|---|---|
| **Pública** | Menor costo inicial, escalabilidad prácticamente ilimitada, sin mantenimiento de hardware | Menor control sobre la infraestructura física, dependencia del proveedor | Aplicaciones nuevas (cloud-native), cargas variables |
| **Privada** | Mayor control y aislamiento, cumplimiento normativo más sencillo | Costos altos, escalabilidad limitada a la capacidad propia | Datos muy sensibles, regulaciones estrictas |
| **Híbrida** | Permite migrar gradualmente, mantiene datos críticos en infraestructura propia mientras escala lo demás en la nube pública | Mayor complejidad de integración y de red entre ambos entornos | Empresas en proceso de migración con sistemas legados que no se pueden mover de inmediato |

### Selección y justificación

Se selecciona el **modelo híbrido**.

La empresa del contexto está **en proceso de migración**, no partiendo desde cero: probablemente existan sistemas legados (por ejemplo, un sistema contable interno o una base de datos histórica) que no es viable mover de inmediato por riesgo, costo o requisitos de cumplimiento. El modelo híbrido permite:

1. **Migración gradual:** mover primero los componentes sin estado (frontend, funciones de notificación) a la nube pública, dejando los sistemas más sensibles on-premise mientras se evalúan.
2. **Seguridad y cumplimiento:** los datos más críticos (financieros, datos personales regulados) permanecen bajo control directo de la organización mientras se define la estrategia de cumplimiento en la nube.
3. **Costos controlados durante la transición:** se evita una migración "big bang" costosa y riesgosa.
4. **Escalabilidad donde se necesita:** la capa pública absorbe los picos de demanda (por ejemplo, la API y el frontend), mientras la capa privada mantiene estabilidad para los procesos internos críticos.

A medida que la migración avance y se valide el cumplimiento normativo en la nube pública, la arquitectura puede evolucionar hacia un modelo público puro.

---

## Lección 4 — Principios de diseño arquitectónico

### Principios aplicados

| Principio | Aplicación concreta en la arquitectura |
|---|---|
| **Modularidad** | La capa servidor se divide en componentes independientes (API, base de datos, storage, identidad, notificaciones) en lugar de un único bloque monolítico. |
| **Desacoplamiento** | La comunicación entre la API y el servicio de notificaciones ocurre vía eventos asíncronos (cola/bus de mensajes), no por llamada directa, evitando que un componente lento bloquee a otro. |
| **Elasticidad** | La API y el frontend escalan horizontalmente de forma automática según demanda; las funciones de notificación escalan a cero cuando no hay eventos. |
| **Resiliencia** | Existen múltiples instancias de la API detrás de un balanceador de carga, y la base de datos cuenta con réplica para conmutación ante fallos. |
| **Seguridad** | Todo el tráfico entrante pasa por una puerta de enlace (API Gateway) que centraliza autenticación, control de acceso y filtrado de tráfico malicioso. |

### Diagrama conceptual — Vista de Contexto (C4 Nivel 1)

```mermaid
C4Context
    title Diagrama de Contexto - Plataforma de negocio en la nube

    Person(usuario, "Usuario de negocio", "Accede desde navegador web")
    System(plataforma, "Plataforma de gestión", "Sistema cliente-servidor migrado a un modelo híbrido")
    System_Ext(proveedorIdentidad, "Proveedor de identidad (SaaS)", "Autenticación y gestión de usuarios")
    System_Ext(sistemaLegado, "Sistema legado on-premise", "Datos históricos/críticos que permanecen en infraestructura privada")

    Rel(usuario, plataforma, "Usa", "HTTPS")
    Rel(plataforma, proveedorIdentidad, "Valida identidad", "OAuth2/OIDC")
    Rel(plataforma, sistemaLegado, "Sincroniza datos críticos", "VPN / enlace privado")
```

### Diagrama conceptual — Vista de Contenedores (C4 Nivel 2)

```mermaid
C4Container
    title Diagrama de Contenedores - Capa cliente y capa servidor

    Person(usuario, "Usuario de negocio")

    System_Boundary(nubePublica, "Nube pública") {
        Container(frontend, "Aplicación Web (SPA)", "PaaS - Hosting estático/CDN", "Capa cliente")
        Container(gateway, "API Gateway", "PaaS", "Punto único de entrada, autenticación y enrutamiento")
        Container(api, "API de negocio", "PaaS - Plataforma de aplicaciones", "Lógica de negocio")
        Container(bd, "Base de datos", "PaaS - Base de datos administrada", "Datos transaccionales")
        Container(storage, "Almacenamiento de archivos", "IaaS - Object Storage", "Adjuntos y reportes")
        Container(notif, "Función de notificaciones", "FaaS", "Envío asíncrono de correos/eventos")
    }

    System_Ext(identidad, "Proveedor de identidad", "SaaS")
    System_Boundary(nubePrivada, "Infraestructura privada") {
        Container(legado, "Sistema legado", "On-premise", "Datos críticos/históricos")
    }

    Rel(usuario, frontend, "Usa", "HTTPS")
    Rel(frontend, gateway, "Consume API", "HTTPS/REST")
    Rel(gateway, identidad, "Valida token", "OIDC")
    Rel(gateway, api, "Enruta solicitudes")
    Rel(api, bd, "Lee/escribe", "SQL")
    Rel(api, storage, "Sube/descarga archivos")
    Rel(api, notif, "Publica evento", "Cola/bus de mensajes")
    Rel(api, legado, "Sincroniza", "Enlace privado/VPN")
```

### Decisiones de diseño documentadas

- El **API Gateway** centraliza autenticación, lo que permite que la API de negocio no tenga que reimplementar lógica de seguridad en cada endpoint.
- La comunicación entre **API** y **notificaciones** es asíncrona (evento → cola → función), de modo que un correo lento de enviar no retrasa la respuesta al usuario.
- El **almacenamiento de archivos** se mantiene como servicio independiente (no embebido en la base de datos), siguiendo el principio de que cada tipo de dato debe vivir en el almacén más adecuado para su naturaleza.
- El **enlace con el sistema legado** se aísla detrás de una conexión privada (VPN/enlace dedicado), evitando exponer la infraestructura on-premise directamente a internet.

---

## Lección 5 — Atributos de calidad en la arquitectura

### Resiliencia y tolerancia a fallos

| Estrategia | Cómo se aplica |
|---|---|
| **Redundancia multi-zona** | La API y la base de datos se despliegan en al menos dos zonas de disponibilidad distintas. |
| **Balanceo de carga** | Un balanceador distribuye el tráfico entre instancias de la API; si una instancia falla, el tráfico se redirige automáticamente. |
| **Reintentos y backoff** | Las llamadas entre la API y servicios externos (identidad, legado) implementan reintentos con espera incremental ante fallos transitorios. |
| **Desacoplamiento por colas** | Si el servicio de notificaciones falla momentáneamente, los eventos quedan en cola y se procesan al recuperarse, sin perder información. |

### Seguridad

| Medida | Cómo se aplica |
|---|---|
| **Cifrado en tránsito** | Todo el tráfico entre cliente, gateway y API viaja sobre HTTPS/TLS. |
| **Cifrado en reposo** | La base de datos y el almacenamiento de objetos cifran los datos almacenados. |
| **Control de acceso centralizado** | El API Gateway valida el token emitido por el proveedor de identidad antes de enrutar cualquier solicitud. |
| **Principio de mínimo privilegio** | Cada componente (API, función de notificaciones) cuenta solo con los permisos estrictamente necesarios sobre base de datos y almacenamiento. |
| **Aislamiento de la red privada** | El sistema legado solo es accesible mediante un enlace privado/VPN, nunca expuesto directamente a internet. |

### Escalabilidad

| Mecanismo | Cómo se aplica |
|---|---|
| **Auto-escalado horizontal** | La cantidad de instancias de la API crece o decrece automáticamente según métricas de carga (CPU, número de solicitudes). |
| **CDN para el frontend** | La aplicación web se distribuye desde nodos cercanos al usuario, reduciendo latencia y carga sobre el origen. |
| **Escalado a cero (FaaS)** | El servicio de notificaciones no consume recursos cuando no hay eventos pendientes, y escala hacia arriba solo durante picos de uso. |
| **Particionamiento de datos** | A futuro, la base de datos puede particionarse (sharding) si el volumen de datos transaccionales crece significativamente. |

### Integración de los atributos de calidad

Los tres atributos no actúan de forma aislada: el **desacoplamiento por colas** (resiliencia) es lo que permite que el **escalado a cero** de las funciones de notificación (escalabilidad) no implique pérdida de eventos. De la misma forma, el **API Gateway** que centraliza la **seguridad** es también el punto donde se aplican políticas de límite de tasa (*rate limiting*), que protegen la **escalabilidad** del sistema ante abusos o picos anómalos de tráfico. La arquitectura híbrida definida en la Lección 3 se sostiene gracias a que el enlace con el sistema legado está protegido (seguridad) y tolera caídas temporales sin bloquear el resto del sistema (resiliencia).

---

## Conclusión

La arquitectura propuesta para la plataforma de negocio combina un modelo de implementación **híbrido** —adecuado al proceso de migración en curso— con una asignación de modelos de servicio que privilegia **PaaS** para los componentes de negocio, **IaaS** para almacenamiento básico, **SaaS** para identidad y **FaaS** para procesamiento asíncrono puntual. Sobre esa base, los principios de modularidad, desacoplamiento, elasticidad y resiliencia se traducen en mecanismos concretos de seguridad, tolerancia a fallos y escalabilidad, cumpliendo los atributos de calidad exigidos en la consigna del proyecto.
