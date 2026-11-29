# ALL-194: Casos de Uso del MVP, Evolución de Pantallas y Guion de Demostración

- **Identificador de tarea:** [ALL-194](https://linear.app/allin1/issue/ALL-194/sprint-final-s4-casos-de-uso-y-demo-actualizar-casos-de-uso-pantallas)
- **Título:** `[Sprint final S4] [Casos de uso y demo] Actualizar casos de uso pantallas y recorrido de demostración`
- **Responsable:** Francisco Barriga (Frontend / Integración)
- **Fecha de corte y versión:** 29 de noviembre de 2026
- **Rama Git:** `docs/ALL-194-casos-de-uso-y-demo`
- **Commit base de referencia:** `cb19d14` (develop con PR #366, #370, #371 y #372 fusionados)
- **Entorno:** Local Docker Compose (`--profile orders --profile media --profile chat`) y despliegue Next.js 16 (Turbopack) / Go 1.22.

---

## 1. Resumen Ejecutivo y Objetivos

El propósito de esta entrega es alinear formalmente los artefactos conceptuales del **Sprint 0** (casos de uso preliminares y bocetos iniciales) con las **capacidades reales demostrables del MVP** en la semana de cierre y defensa final.

De acuerdo a la replanificación docente del 20/11/2026 y el cierre del MVP al 25/11/2026:
1. Se depuran los casos de uso para reflejar con honestidad los permisos y capacidades de los actores reales.
2. Se diferencian explícitamente las funcionalidades implementadas y operativas de aquellas planeadas en el Sprint 0 que fueron diferidas.
3. Se establece la trazabilidad entre los mockups históricos del Sprint 0 y las pantallas finales del MVP.
4. Se proporciona un **Guion de Demostración (Demo Script)** estructurado, repetible y con un **Plan de Contingencia** claro ante fallos de entorno durante la defensa.

---

## 2. Matriz de Actores y Permisos del MVP

A diferencia del planteamiento preliminar genérico, el sistema en su versión final distingue cuatro actores con fronteras de autorización precisas:

| Actor | Tipo | Descripción y Permisos Reales en el MVP |
| :--- | :--- | :--- |
| **Usuario Visitante (No Autenticado)** | Humano / Externo | Puede explorar el catálogo público, filtrar publicaciones por categoría/texto, visualizar el detalle de publicaciones públicas y los perfiles públicos de vendedores. No puede contratar, publicar ni chatear sin iniciar sesión. |
| **Usuario Comprador (Cliente)** | Humano / Autenticado | Usuario registrado con sesión activa (JWT). Puede contratar publicaciones de terceros creando órdenes tipo OFERTA, ingresar notas y fecha/horario tentativo, consultar *"Mis Compras"* en `/ordenes`, cancelar órdenes en estados permitidos, confirmar recepción de servicios entregados y emitir calificaciones reales (1 a 5 estrellas + comentario). |
| **Usuario Vendedor (Proveedor)** | Humano / Autenticado | Usuario registrado con sesión activa. Puede crear publicaciones con fotos (procesadas por Media/Cloudinary) y regiones de Chile, consultar *"Mis Ventas"* en `/ordenes`, aceptar o cancelar órdenes entrantes, marcar servicios como *"Entregado"* y recibir reseñas persistidas en su perfil público. No puede auto-contratar sus propias publicaciones. |
| **Servicio de Almacenamiento CDN (Cloudinary)** | Sistema de Apoyo | Servicio externo desacoplado que almacena y sirve imágenes optimizadas y portadas de publicaciones y avatares de perfil con enlaces seguros HTTPS gestionados por el microservicio `media`. |

---

## 3. Matriz de Casos de Uso: MVP Real vs Funciones Diferidas

### 3.1. Casos de Uso Implementados y Demostrables en el MVP

| Código CU | Caso de Uso | Actor Primario | Precondiciones | Resultado Verificable en MVP |
| :--- | :--- | :--- | :--- | :--- |
| **CU-01** | **Registrarse e Iniciar Sesión** | Usuario | Correo no registrado previamente. | Generación de credenciales JWT, almacenamiento seguro de sesión en frontend y redirección al inicio con menú contextualizado. |
| **CU-02** | **Explorar y Filtrar Catálogo** | Usuario | Ninguna. | Listado dinámico de publicaciones con búsqueda por término, filtrado por categorías de servicio y ordenamiento. |
| **CU-03** | **Ver Detalle de Publicación** | Usuario | Publicación existente en catálogo. | Muestra imágenes nítidas, región/ciudad, descripción, precio en CLP, foto y nombre del vendedor real enlazado a su `/perfil/[id]`. Bloquea botón de contratar si la publicación pertenece al usuario logueado. |
| **CU-04** | **Consultar Perfil Público** | Usuario | ID de vendedor numérico válido. | Despliega datos reales del vendedor sin mocks (nombre, fecha de registro, publicaciones activas) y reseñas reales de clientes previos. Muestra advertencia clara de elementos no disponibles en MVP. |
| **CU-05** | **Publicar Servicio** | Vendedor | Sesión activa iniciada. | Formulario con título, descripción, precio, categoría, selector de 16 regiones de Chile + comuna libre, y hasta 5 fotos procesadas y optimizadas por el microservicio `media`. |
| **CU-06** | **Contratar Publicación (OFERTA)** | Comprador | Sesión activa, no ser el dueño de la publicación, no tener orden activa idéntica. | Modal con ingreso de fecha/horario tentativo, lugar y notas al vendedor. Crea orden en estado `SOLICITADA` e inicia automáticamente conversación en `/mensajes`. |
| **CU-07** | **Gestión de Órdenes y Doble Confirmación** | Vendedor / Comprador | Existencia de orden activa en `/ordenes`. | Recorrido formal: `SOLICITADA` → Vendedor acepta (`ACEPTADA`) → Vendedor marca entrega (`ENTREGADA`) → Comprador confirma recepción (`COMPLETADA`) o cancelación justificada (`CANCELADA`). |
| **CU-08** | **Calificar y Dejar Reseña** | Comprador | Orden en estado `COMPLETADA`. | Modal con selección de 1 a 5 estrellas y texto de reseña. Persiste en tabla `order_reviews` de `orders_db` y actualiza inmediatamente el promedio y listado en `/perfil/[id]`. |
| **CU-09** | **Chat y Coordinación Directa** | Usuario Autenticado | Existencia de orden o interés en publicación. | Mensajería contextual en `/mensajes` con selector de conversaciones activas, historial de mensajes y primer mensaje automático de contratación. |
| **CU-10** | **Notificaciones y Badges de Pendientes** | Usuario Autenticado | Órdenes pendientes de acción o mensajes sin leer. | Insignias visuales en el menú superior (*Mi Perfil*) y en pestañas internas (*Mis Órdenes* / *Mensajes*) indicando requerimientos de acción. |

### 3.2. Casos de Uso del Sprint 0 Diferidos Honestamente para Etapas Posteriores

Con el fin de evitar impresiones falsas y cumplir con los criterios de evaluación docente:

1. **Pasarela de Pagos Transbank / Webpay (Bocetos `boceto pagos cliente.png` y `boceto pagos proveedor.png`):**
   * *Estado:* **Diferido.**
   * *Justificación:* Se acordó que el MVP opera bajo la modalidad de **Contratación de Servicios (OFERTA)** con liquidación presencial/acordada entre las partes. La interfaz retiró el cuadro de "Información de pagos" para no simular transacciones bancarias inexistentes.
2. **Calendario y Agendamiento Automatizado (`boceto calendario y agendamiento.png`):**
   * *Estado:* **Diferido.**
   * *Justificación:* Se simplificó a campos estructurados de fecha/horario tentativo y lugar dentro del modal de contratación y notas de la orden, dejando la coordinación fina en el chat integrado.
3. **Mesa de Ayuda y Sistema Formal de Disputas (`boceto_soporte.png`):**
   * *Estado:* **Diferido.**
   * *Justificación:* Se canaliza la cancelación mutua con confirmación modal en `/ordenes`. Los reclamos administrativos quedan como alcance post-MVP.
4. **Muro Público de Preguntas y Respuestas (`bocetoPreguntasRespuestas.jpg`):**
   * *Estado:* **Diferido.**
   * *Justificación:* Se reemplazó por el contacto directo en `/mensajes` para proteger la privacidad de los usuarios y agilizar la comunicación bilateral.
5. **Recuperación de Contraseña por Correo (`boceto_recuperar_contraseña.png`):**
   * *Estado:* **Diferido.**
   * *Justificación:* El microservicio IAM se enfocó en el registro, login y emisión de JWT para el MVP. La recuperación mediante servidor SMTP o enlaces temporales quedó planificada para una fase posterior.
6. **Formulario de Preferencias de Usuario (`Boceto_FormularioPreferencias.png`):**
   * *Estado:* **Diferido.**
   * *Justificación:* Se sustituyó por la exploración directa reactiva en `/` y `/explorar`, permitiendo al usuario filtrar dinámicamente por categorías según su necesidad inmediata.

---

## 4. Trazabilidad del Diagrama UML de Casos de Uso

El diagrama oficial de casos de uso del Sprint Final se encuentra versionado con sus fuentes editables y exportaciones de alta resolución en el repositorio:

* **Fuente editable Draw.io:** [`Documentacion Sprint Final/Diagramas Allin1/Diagrama de casos de uso Allin1.drawio`](file:///c:/Users/fbest/Desktop/Allin1_Taller_de_integracion_III/Documentacion%20Sprint%20Final/Diagramas%20Allin1/Diagrama%20de%20casos%20de%20uso%20Allin1.drawio)
* **Exportación vectorial SVG:** [`Documentacion Sprint Final/Diagramas Allin1/Diagrama de casos de uso Allin1.svg`](file:///c:/Users/fbest/Desktop/Allin1_Taller_de_integracion_III/Documentacion%20Sprint%20Final/Diagramas%20Allin1/Diagrama%20de%20casos%20de%20uso%20Allin1.svg)
* **Exportación PNG de alta resolución:** [`Documentacion Sprint Final/Diagramas Allin1/Diagrama de casos de uso Allin1.png`](file:///c:/Users/fbest/Desktop/Allin1_Taller_de_integracion_III/Documentacion%20Sprint%20Final/Diagramas%20Allin1/Diagrama%20de%20casos%20de%20uso%20Allin1.png)
* **Antecedente histórico del Sprint 0:** [`Documentacion Sprint 0/Diagramas Allin1/Diagrama de casos de uso Allin1.png`](file:///c:/Users/fbest/Desktop/Allin1_Taller_de_integracion_III/Documentacion%20Sprint%200/Diagramas%20Allin1/Diagrama%20de%20casos%20de%20uso%20Allin1.png)

### Relaciones Clave del Modelo UML Actualizado:
* **Generalización de Actores:** `Vendedor` y `Comprador` heredan del actor base `Usuario`.
* **Inclusiones (`<<include>>`):**
  - `Iniciar Sesión` y `Registrarse` incluyen obligatoriamente `Validar Credenciales (JWT)`.
  - `Contratar Publicación (OFERTA)` incluye `Utilizar Chat / Mensajería` (disparo de mensaje automático de coordinación).
  - `Subir Foto de Perfil` y `Subir Imágenes de Portada` incluyen `Procesar Archivo Multimedia` (apoyado por el actor externo `Cloudinary`).
* **Extensiones (`<<extend>>`):**
  - `Ver Detalle de Publicación` extiende `Explorar y Filtrar Publicaciones`.
  - `Aceptar Orden`, `Marcar Servicio Entregado` y `Cancelar Orden` extienden el control de `Consultar Mis Ventas`.
  - `Confirmar Recibido Conforme` y `Cancelar Orden` extienden `Consultar Mis Compras`.
  - `Calificar y Dejar Reseña` extiende condicionalmente a `Confirmar Recibido Conforme` (solo se puede reseñar cuando el comprador cierra la orden como conforme).

---

## 5. Comparativa de Evolución: Mockups Sprint 0 vs Pantallas del MVP

A continuación se describe la correspondencia entre los bocetos iniciales y la interfaz final implementada:

```
┌───────────────────────────────────────────┬───────────────────────────────────────────┐
│ Mockup Histórico (Sprint 0)               │ Implementación Final del MVP              │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ bocetologin.png                           │ /login                                    │
│ Formulario simple con correo y clave.     │ Autenticación JWT real con manejo de      │
│                                           │ errores, tokens persistidos y redirección.│
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ Boceto_Home_Dashboard.png                 │ / (Home) y /publicaciones                 │
│ Banner promocional y grilla básica.       │ Catálogo dinámico consumiendo API, filtro │
│                                           │ por categorías y buscador reactivo.       │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ Boceto_DetallesPublicacion.png            │ /publicaciones/[id]                       │
│ Vista estática con preguntas y pagos.     │ Visor fotográfico con fondo difuminado,  │
│                                           │ moneda CLP, región de Chile real, datos y │
│                                           │ avatar del vendedor, y botón condicional. │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ bocetoCreacionPublicacion.jpg             │ /publicar                                 │
│ Formulario con comuna fija RM.            │ Selector oficial de 16 regiones de Chile, │
│                                           │ comuna libre y subida de hasta 5 fotos.   │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ boceto calendario y agendamiento.png      │ Modal de Contratación (en publicación)    │
│ Calendario visual complejo con horas.     │ Modal integrado con fecha/hora tentativa, │
│                                           │ notas para el vendedor y envío al chat.   │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ boceto pagos proveedor / cliente.png      │ /ordenes (Pestañas Compras y Ventas)      │
│ Formularios de tarjetas y pagos ficticios.│ Dashboard limpio con barra de estados     │
│                                           │ (Solicitada→Aceptada→Entregada→Completada)│
│                                           │ y doble confirmación segura.              │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ boceto mockup calificaciones y reseñas.png│ Modal de Calificación y /perfil/[id]      │
│ Estrellas fijas 4.9 con 28 reseñas mock.  │ Sistema 100% real: 1 a 5 estrellas con    │
│                                           │ comentario guardado en base de datos.     │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ boceto_perfil.png                         │ /perfil (Propio) y /perfil/[id] (Público) │
│ Datos estáticos de ejemplo.               │ Perfil público real sin mocks (ALL-188),  │
│                                           │ reputación y reseñas respaldadas por BD.  │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ boceto_chat.png                           │ /mensajes                                 │
│ Mensajería no vinculada al flujo.         │ Chat enlazado directamente a órdenes, con │
│                                           │ apertura automática desde botón contactar.│
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ boceto_recuperar_contraseña.png           │ (Diferido post-MVP)                       │
│ Formulario de recuperación por email.     │ Autenticación consolidada en /login y     │
│                                           │ /registro mediante tokens JWT seguros.    │
├───────────────────────────────────────────┼───────────────────────────────────────────┤
│ Boceto_FormularioPreferencias.png         │ /explorar y /catalogo/[id]                │
│ Configuración de categorías de interés.   │ Reemplazado por exploración reactiva y    │
│                                           │ filtrado directo por categorías en vivo.  │
└───────────────────────────────────────────┴───────────────────────────────────────────┘
```

---

## 6. Guion Oficial de la Demostración (Live Demo Script)

- **Duración estimada:** 6 a 8 minutos.
- **Objetivo del guion:** Demostrar el flujo de valor integral del producto de manera fluida y sin tropiezos.

### 6.1. Datos de Prueba Preconfigurados

Para asegurar agilidad, se recomienda tener abiertas dos ventanas de navegador (una normal y otra de incógnito):

* **Usuario A (Vendedor):**
  - Email: `carlos.vendedor@allin1.cl`
  - Contraseña: `Password123!`
  - Rol: Prestador de servicios con perfil configurado y foto real.
* **Usuario B (Comprador):**
  - Email: `ana.compradora@allin1.cl`
  - Contraseña: `Password123!`
  - Rol: Cliente que busca contratar y evaluar.

### 6.2. Recorrido Paso a Paso de la Demo

```mermaid
flowchart TD
    Step1["1. Vendedor crea publicación con fotos y región"] --> Step2["2. Comprador busca y entra al detalle"]
    Step2 --> Step3["3. Comprador contrata con fecha/notas"]
    Step3 --> Step4["4. Se genera orden 'Solicitada' y chat automático"]
    Step4 --> Step5["5. Vendedor acepta orden en /ordenes"]
    Step5 --> Step6["6. Vendedor marca 'Entregado'"]
    Step6 --> Step7["7. Comprador marca 'Confirmar recibido'"]
    Step7 --> Step8["8. Comprador califica (estrellas + reseña)"]
    Step8 --> Step9["9. Se verifica reseña real en perfil del vendedor"]
```

#### Paso 1: Exploración y Publicación de Servicio (Ventana Vendedor)
1. Iniciar sesión con la cuenta de `carlos.vendedor@allin1.cl`.
2. Ir a `/publicar`.
3. Completar el formulario:
   - Título: *"Instalación y Mantención Eléctrica Certificada"*.
   - Categoría: *"Hogar / Servicios Básicos"*.
   - Región: *"Región de La Araucanía"* / Comuna: *"Temuco"*.
   - Precio: `$35.000 CLP`.
   - Subir imagen de muestra (procesada vía Cloudinary).
4. Publicar y verificar que aparece en el catálogo principal con nitidez y datos correctos.

#### Paso 2: Búsqueda y Contratación con Notas (Ventana Comprador)
1. En la ventana del Comprador (`ana.compradora@allin1.cl`), navegar a `/`.
2. Usar el filtro por categoría o buscador para encontrar la publicación creada por Carlos.
3. Ingresar a `/publicaciones/[id]`.
4. Destacar al público:
   - Los datos reales del vendedor (nombre, fecha de registro y enlace a su perfil).
   - El precio transparente en pesos chilenos (CLP).
   - El botón *"Contratar"* activo.
5. Hacer clic en *"Contratar"*:
   - Ingresar fecha y horario tentativo: *"Próximo martes 15:00 hrs"*.
   - Notas para el vendedor: *"Revisión de tablero eléctrico y diferencial de cocina"*.
6. Confirmar la contratación.
7. Comprobar que el sistema redirige o confirma la creación de la orden y emite el primer mensaje de coordinación en `/mensajes`.

#### Paso 3: Aceptación y Entrega del Servicio (Ventana Vendedor)
1. Cambiar a la ventana del Vendedor.
2. Observar el badge de notificación en el menú y dirigirse a `/ordenes` tab *"Mis Ventas"*.
3. En la tarjeta de la orden, destacar:
   - Título de la publicación y nombre real de Ana Compradora.
   - Las notas y horario propuestos.
   - Barra de estado en: `[Solicitada] → Aceptada → Entregada → Completada`.
4. El vendedor hace clic en *"Aceptar Orden"*. La orden pasa a estado `ACEPTADA`.
5. Una vez prestado el servicio, el vendedor hace clic en *"Marcar entregado"*. La orden avanza a estado `ENTREGADA`.

#### Paso 4: Doble Confirmación, Cierre y Reseña Real (Ventana Comprador)
1. Cambiar a la ventana del Comprador y entrar a `/ordenes` tab *"Mis Compras"*.
2. Verificar que la orden ahora se encuentra en estado `ENTREGADA`, mostrando el botón verde *"Confirmar recibido"*.
3. El comprador hace clic en *"Confirmar recibido"*.
4. Se despliega automáticamente el **Modal de Calificación y Reseña**:
   - Seleccionar `5 Estrellas`.
   - Escribir comentario: *"Excelente trabajo, muy puntual y dejó todo funcionando impecable. Recomendado al 100%"*.
5. Presionar *"Enviar Calificación"*.
6. La orden pasa a estado definitivo `COMPLETADA`.

#### Paso 5: Verificación del Impacto Real en el Perfil Público (Cierre del Ciclo)
1. Hacer clic en el nombre de Carlos en la tarjeta de la orden para navegar a `/perfil/[id]`.
2. Verificar en vivo:
   - Que las estrellas promedio y cantidad de reseñas se actualizaron con datos de la base de datos (`order_reviews`).
   - Que el comentario de Ana aparece listado en la sección de opiniones.
   - Que las opciones no disponibles en el MVP (ej. botón de contacto complementario) se mantienen debidamente señalizadas sin datos engañosos.

---

## 7. Plan de Contingencia (Fallback ante Fallos en Vivo)

Si durante la presentación en vivo ocurre un corte de red, indisponibilidad del clúster K8s o un problema con Docker local:

| Escenario de Falla | Acción Inmediata de Mitigación |
| :--- | :--- |
| **Fallo de conexión a Internet / Cloudinary** | Levantar las publicaciones locales pre-cargadas que ya cuentan con URLs almacenadas en caché, o continuar la demostración utilizando las imágenes por defecto integradas en el repositorio sin detener el discurso. |
| **Caída de base de datos o microservicio Go** | Ejecutar script de reinicio rápido en terminal secundaria: `docker compose restart orders backend-gateway`. Si persiste, proyectar el recorrido visual respaldado en la galería de capturas de alta resolución disponible en `docs/evidencias-y-backlog/`. |
| **Problema de credenciales o login bloqueado** | Utilizar los tokens de prueba de respaldo listados en `authService.test.mjs` o inyectar directamente sesión válida en `localStorage` mediante la consola de desarrollo del navegador. |

---

## 8. Verificación de Criterios de Aceptación (Checklist)

- [x] **Actores y casos de uso coinciden con permisos y capacidades reales del MVP:** Definidos 4 actores y 10 casos de uso funcionales, diferenciando con honestidad los 4 casos de uso diferidos del Sprint 0.
- [x] **Las pantallas utilizadas tienen datos verificables y los elementos pendientes quedan señalados:** Tabla comparativa mockup vs pantalla real con rutas exactas y estados sin mocks.
- [x] **Hay demo reproducible y respaldo visual, más fuente editable/exportación del diagrama con versión:** Guion cronológico de 5 pasos con dos actores, plan de contingencia y enlaces a las fuentes `.drawio`, `.svg` y `.png` en `Documentacion Sprint Final/Diagramas Allin1/`.
