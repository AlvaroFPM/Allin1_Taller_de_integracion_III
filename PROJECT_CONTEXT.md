# PROJECT_CONTEXT.md — Contexto del Proyecto Allin1

> Documento de referencia interna para el equipo. Describe la arquitectura,
> convenciones, despliegue y deuda técnica del proyecto.

---

## 1. Visión General

Allin1 es un marketplace universitario compuesto por microservicios Go
(IAM, Catalog, Media) con un frontend Next.js.

## 2. Repositorio

Monorepo con la siguiente estructura principal:

```
backend-go/              # Monorepo Go (Clean Architecture)
  cmd/                   # Ejecutables por microservicio
  internal/              # Código compartido (services, models, middleware)
  api/proto/             # Contratos .proto (gRPC + gRPC-Gateway)
  api/openapi/           # Swagger JSON generado automáticamente por protoc
  k8s/                   # Manifiestos Kubernetes
    iam/                 # Microservicio IAM (auth)
    gateway/             # API Gateway Nginx
frontend-marketplace/    # Frontend Next.js
Documentacion Sprint 0/  # Documentación de diseño y negocio
```

## 3. Stack Tecnológico

- **Backend**: Go, gRPC, gRPC-Gateway, GORM, PostgreSQL
- **Frontend**: Next.js
- **Infraestructura**: Kubernetes (cluster UCT), Docker, Nginx
- **CI/CD**: GitHub Actions

## 4. Arquitectura Backend Go

El backend sigue Clean Architecture dentro de un monorepo Go:

| Capa | Directorio | Responsabilidad |
|------|-----------|-----------------|
| Entrypoint | `cmd/<servicio>/main.go` | Inicialización: conectar BD, levantar gRPC + Gateway |
| Contrato | `api/proto/` | Definiciones `.proto` (gRPC + REST vía `google.api.http`) |
| Controlador | `internal/api/` | Handlers gRPC — reciben request, llaman al service |
| Lógica | `internal/service/` | Lógica de negocio pura, sin conocer HTTP/gRPC |
| Modelo | `internal/models/` | Structs GORM que mapean a tablas PostgreSQL |
| Datos | `internal/database/` | Conexión a PostgreSQL (GORM) |
| Middleware | `internal/middleware/` | Interceptores gRPC (autenticación JWT, etc.) |

### Variables de entorno del backend

| Variable | Valor por defecto | Descripción |
|----------|------------------|-------------|
| `DB_HOST` | (ninguno) | Host de PostgreSQL |
| `DB_PORT` | (ninguno) | Puerto de PostgreSQL |
| `DB_USER` | (ninguno) | Usuario de PostgreSQL |
| `DB_PASSWORD` | (ninguno) | Password de PostgreSQL |
| `DB_NAME` | (ninguno) | Nombre de la base de datos |
| `DB_SSLMODE` | (ninguno) | Modo SSL para la conexión |
| `GRPC_PORT` | (ninguno) | Puerto del servidor gRPC |
| `HTTP_PORT` | (ninguno) | Puerto del gRPC-Gateway (REST) |
| `JWT_SECRET` | (ninguno) | Clave HS256 para firmar/verificar JWT. Si está vacía, el código usa el fallback inseguro `"super-secret-key-development-only"` (NO es panic). Usada en `internal/service/auth_service.go` (`generateJWT`) e `internal/middleware/jwt_interceptor.go`. Generar con `openssl rand -hex 32`. |

## 5. Microservicios

| Servicio | Puerto gRPC | Puerto HTTP (Gateway) | Descripción |
|----------|------------|----------------------|-------------|
| IAM      | 50051      | 8080                 | Autenticación (register, login, profile) |
| Catalog  | 50052      | 8082                 | Publicaciones del marketplace |
| Media    | —          | 8083                 | Gestión de imágenes y subida a Cloudinary (`cmd/media`) |
| Orders   | 50053      | 8084                 | Gestión de órdenes y contrataciones (`cmd/orders/main.go`; despliegue del MVP en ALL-151/ALL-186) |
| Chat     | 50054      | 8085                 | Mensajería entre usuarios (`cmd/chat/main.go`; complemento para el MVP) |
| Gateway  | —          | 8080                 | Reverse proxy Nginx, único punto de entrada externo |
| Frontend | —          | 3000                 | Next.js (standalone), marketplace UI |

### 5.1 API Gateway (`backend-go/k8s/gateway/`)

El API Gateway es un reverse proxy Nginx que actúa como punto de entrada
único para todos los microservicios. Reemplaza el esquema anterior donde
el Ingress apuntaba directamente al Service `iam`.

**Flujo de tráfico:**
```
Internet
  → student-aalarcon.dev.censei.cl (DNS → proxy.inf.uct.cl)
    → Ingress Controller (nginx del cluster)
      → Service api-gateway (ClusterIP, port 80)
        → Pod Nginx (port 8080)
          → /v1/auth/*       → Service iam:8080     → Pod IAM (Go)
          → /v1/publications → Service catalog:8082 → Pod Catalog (Go)
          → /v1/categories   → Service catalog:8082 → Pod Catalog (Go)
          → /v1/orders       → Service orders:8084  → Pod Orders (Go)
          → /v1/ordenes      → Service orders:8084  → Pod Orders (Go)
          → /v1/chat         → Service chat:8085    → Pod Chat (Go)
          → /*               → 404 JSON
```

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `configmap.yaml` | ConfigMap `api-gateway-config` | Configuración Nginx (`default.conf`) |
| `deployment.yaml` | Deployment `api-gateway` | Pod Nginx (nginxinc/nginx-unprivileged:1.27-alpine) |
| `service.yaml` | Service `api-gateway` | ClusterIP, port 80 → targetPort 8080 |
| `ingress.yaml` | Ingress `api-gateway` | Expone el gateway al exterior (host + path /) |

**Resolución Dinámica de Upstreams (variable + resolver):**
> Para las rutas de `orders` y `chat`, Nginx utiliza directivas `set $upstream ...` con `proxy_pass $upstream` combinadas con `resolver 10.43.40.162 valid=10s ipv6=off;` (CoreDNS del clúster).
> Si se usara una URL literal (`proxy_pass http://orders:8084;`), Nginx resolvería el nombre únicamente durante el arranque del Pod; si el Service o Pod aún no existe, Nginx falla y el gateway entra en `CrashLoopBackOff`, tirando abajo todo el tráfico.
> Al usar variables + resolver, la resolución DNS ocurre bajo demanda en tiempo de ejecución (runtime). Si el servicio upstream aún no está desplegado, Nginx simplemente responderá `502 Bad Gateway` en esas rutas sin afectar a `iam`, `catalog` ni la disponibilidad general del gateway.

**Orden de apply para el gateway:**
```
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

> **IMPORTANTE**: Para los microservicios con upstream literal (iam, catalog), el gateway requiere que sus Services ya existan al arrancar. Para los servicios con upstream dinámico por variable (orders, chat), Nginx puede arrancar incluso si sus Services no existen aún.

## 6. Docker Compose (desarrollo local)

- `JWT_SECRET` se inyecta al servicio `iam` vía `${JWT_SECRET}` desde `.env`
- Passwords de PostgreSQL vía `${POSTGRES_PASSWORD_IAM}`, `${POSTGRES_PASSWORD_CATALOG}`, `${POSTGRES_PASSWORD_ORDERS}` y `${POSTGRES_PASSWORD_CHAT}`
- Ver `.env.example` para la lista completa de variables y `node scripts/gen-env.js` para generación automática de secretos en desarrollo.
- **Servicios bajo perfiles (`orders` y `chat`)**:
  - `postgres_orders` (perfil `orders`): PostgreSQL 16 Alpine, puerto host `5437:5432`, base de datos `orders_db`, volumen `orders_db_data`.
  - `postgres_chat` (perfil `chat`): PostgreSQL 16 Alpine, puerto host `5436:5432`, base de datos `chat_db`, volumen `chat_db_data`.
  - `orders` (perfil `orders`): Build con `backend-go/Dockerfile.orders`, puerto HTTP `8084:8084` publicado (gRPC 50053 no publicado en host), depende de `postgres_orders` (healthy). Sin healthcheck de Compose por basarse en imagen `scratch` (sin `wget` ni shell).
  - `chat` (perfil `chat`): Build con `backend-go/Dockerfile.chat`, puerto HTTP `8085:8085` publicado (gRPC 50054 no publicado en host), depende de `postgres_chat` (healthy). Sin healthcheck de Compose por basarse en imagen `scratch`.
  - Comando para levantar los servicios con perfiles: `docker compose --profile orders --profile chat up -d --build` (requiere `POSTGRES_PASSWORD_ORDERS` y `POSTGRES_PASSWORD_CHAT` en el `.env` local).
  - `make up` y `docker compose up` estándar (sin perfiles) continúan levantando únicamente los servicios base (`postgres_iam`, `postgres_catalog`, `postgres_media`, `iam`, `catalog`, `media`, `frontend-marketplace`).
- **Mapa de puertos de bases de datos en el host**:
  - IAM: `5433`
  - Catalog: `5434`
  - Media: `5435`
  - Chat: `5436`
  - Orders: `5437` (reasignado para resolver choque previo con Media en 5435)
- **Mapa de puertos HTTP en el host**:
  - Frontend: `3000`
  - IAM: `8081`
  - Catalog: `8082`
  - Media: `8083`
  - Orders: `8084`
  - Chat: `8085`
- **Volúmenes persistentes**: `iam_db_data`, `catalog_db_data`, `media_db_data`, `orders_db_data`, `chat_db_data`.

## 7. Convenciones de Naming

- Labels Kubernetes: `app`, `project: allin1`, `tier: backend|frontend`
- Namespace: `student-aalarcon`
- Secretos K8s: `<servicio>-db-secret` (ej. `iam-db-secret`)
- Imágenes Docker Hub: `am4roo/allin1-<servicio>-<stack>:<tag>`
  - Tag vigente de IAM: `am4roo/allin1-iam-go:20261101-754d95d`
  - Tag vigente de Catalog: `am4roo/allin1-catalog-go:20261101-754d95d`
  - Imagen de Orders: `am4roo/allin1-orders-go:<tag>` (tag en manifiesto K8s: `TAG_A_DEFINIR`, sin build oficial aún)
  - Imagen de Chat: `am4roo/allin1-chat-go:<tag>` (tag en manifiesto K8s: `TAG_A_DEFINIR`, sin build oficial aún)
  - Ejemplo frontend (vigente): `am4roo/allin1-frontend-next:20261101-754d95d`
  - **Formato de tag recomendado**: `YYYYMMDD-<hash-corto-git>` (NO usar `latest`)

## 8. Kubernetes

### Namespace

Todos los recursos se despliegan en `student-aalarcon`.

### Manifiestos de IAM (`backend-go/k8s/iam/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `namespace.yaml` | Namespace | Namespace `student-aalarcon` |
| `configmap.yaml` | ConfigMap `iam-db-config` | Variables no sensibles (DB_HOST, DB_PORT) |
| `secret.example.yaml` | Secret `iam-db-secret` (template) | Variables sensibles (DB_*, JWT_SECRET) |
| `postgres-iam.yaml` | Deployment + Service | PostgreSQL para IAM |
| `deployment.yaml` | Deployment `iam` | Microservicio IAM (Go) |
| `service.yaml` | Service `iam` | ClusterIP, port 8080 |

**Orden de apply para IAM:**
```
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml          # (copia de secret.example.yaml con valores reales)
kubectl apply -f postgres-iam.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Manifiestos de Catalog (`backend-go/k8s/catalog/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `secret.example.yaml` | Secret `catalog-db-secret` (template) | Variables sensibles de PostgreSQL (`DB_*`) |
| `configmap.yaml` | ConfigMap `catalog-db-config` | Variables no sensibles (`DB_HOST`, `DB_PORT`, `GRPC_PORT`, `HTTP_PORT`) |
| `postgres-catalog.yaml` | PVC + StatefulSet + Service | PostgreSQL para Catalog (StatefulSet + headless Service) |
| `deployment.yaml` | Deployment `catalog` | Microservicio Catalog (Go) — puertos 8082 (HTTP) y 50052 (gRPC) |
| `service.yaml` | Service `catalog` | ClusterIP, port 8082 |
| `hpa.yaml` | HorizontalPodAutoscaler `catalog-hpa` | Escalado automático 1→2 réplicas por CPU (60 % del request) |

**Orden de apply para Catalog:**
```bash
# 1. Secretos de BD
cp secret.example.yaml secret.yaml
# Configurar contraseñas con openssl rand -hex 16
kubectl apply -f secret.yaml

# 2. ConfigMap no sensible
kubectl apply -f configmap.yaml

# 3. Base de datos PostgreSQL
kubectl apply -f postgres-catalog.yaml

# 4. Deployment de Catalog (tras build y reemplazo de TAG_A_DEFINIR)
kubectl apply -f deployment.yaml

# 5. Service interno
kubectl apply -f service.yaml

# 6. HPA (DESPUÉS de deployment.yaml; requiere Metrics Server activo)
kubectl apply -f hpa.yaml

# 7. Actualización del API Gateway
kubectl apply -f ../gateway/configmap.yaml
kubectl rollout restart deployment/api-gateway
```

### Dimensionamiento de recursos y cuota del namespace

#### (a) ResourceQuota y LimitRange del namespace `student-aalarcon`

**ResourceQuota `student-provisioner-quota`:**

| Recurso | Límite total |
|---------|-------------|
| `requests.cpu` | 1 (1000m) |
| `limits.cpu` | 2 (2000m) |
| `requests.memory` | 1088Mi |
| `limits.memory` | 2624Mi |
| `pods` | 12 |
| `persistentvolumeclaims` | 3 |
| `services` | 10 |

**LimitRange (por contenedor):**

| Campo | CPU | Memoria |
|-------|-----|---------|
| Mínimo (`min`) | 25m | 64Mi |
| Máximo (`max`) | 500m | 512Mi |

#### (b) Memoria: ANTES y DESPUÉS del recorte (ticket ALL-122)

| Servicio | requests ANTES | requests DESPUÉS | limits ANTES | limits DESPUÉS |
|----------|---------------|-----------------|-------------|----------------|
| catalog (×1) | 128Mi | 64Mi | 512Mi | 256Mi |
| iam (×1) | 256Mi | 64Mi | 512Mi | 256Mi |

Con 1 réplica de Catalog (estado esperado tras aplicar ALL-122):

| Concepto | requests.memory | limits.memory |
|----------|----------------|---------------|
| Suma total del namespace (1× catalog + 1× iam + resto) | 832Mi | 2112Mi |
| Cuota disponible | 1088Mi | 2624Mi |
| Margen restante | 256Mi | 512Mi |

Con 2 réplicas de Catalog activas (HPA en máximo):

| Concepto | requests.memory | limits.memory |
|----------|----------------|---------------|
| Suma total del namespace (2× catalog + 1× iam + resto) | ~896Mi | ~2368Mi |
| Cuota disponible | 1088Mi | 2624Mi |
| Margen restante | ~192Mi | ~256Mi |

#### (c) Mediciones de consumo de memoria

| Servicio | Reposo | Pico (100 VUs, 30s) | Fuente |
|----------|--------|---------------------|--------|
| Catalog | 9,4 MiB | 19,1 MiB | Docker local (aproximado) |
| IAM | ~9 MiB | — | Docker local (aproximado) |
| Frontend (Next.js) | 62 MiB | — | Clúster UCT (`kubectl exec` leyendo `/sys/fs/cgroup/memory.current`; incluye caché de página) |

> Las mediciones de Catalog e IAM se obtuvieron en Docker local y son aproximadas; el consumo real en el clúster puede diferir levemente.

#### (d) Parámetros del HPA y observabilidad

- **`averageUtilization: 60`**: el HPA escala cuando el promedio de CPU supera el 60 % de `requests.cpu` (100m), es decir **60m de CPU consumidos** en promedio por Pod.
- **`minReplicas: 1` / `maxReplicas: 2`**: limitado por la cuota del namespace.
- **`scaleUp.stabilizationWindowSeconds: 0`**: escala inmediatamente al detectar carga.
- **`scaleDown.stabilizationWindowSeconds: 300`**: espera 5 minutos antes de reducir réplicas.
- Los estudiantes **no pueden usar `kubectl top`** (acceso `Forbidden` a `metrics.k8s.io`). El consumo se puede observar en la columna `TARGETS` de:
```bash
kubectl get hpa catalog-hpa -n student-aalarcon
```

#### (e) Implicancias del rolling update con 1 réplica

Los Deployments de este proyecto usan la estrategia por defecto (`RollingUpdate`) con `maxSurge: 0` y `maxUnavailable: 1`. Con una sola réplica activa, durante un `kubectl rollout`, el Pod existente se elimina antes de que el nuevo arranque, lo que implica **unos segundos sin servicio** en ese microservicio. Esto es aceptable en el entorno universitario actual.

### Prueba de carga del HPA (ALL-122)

Para validar el escalado automático del microservicio Catalog en el clúster sin exceder la cuota de memoria, se utiliza el script `load_test.js` en modo rampa gradual contra el API Gateway:

```bash
k6 run -e BASE_URL=https://student-aalarcon.dev.censei.cl -e MODE=ramp load_test.js
```

**Variables de entorno disponibles:**
- `BASE_URL`: URL base del entorno (por defecto `http://localhost:8082`).
- `MODE`: `constant` (VUs fijos) o `ramp` (etapas progresivas).
- `USERS`: Cantidad de VUs en modo constante (por defecto `1`).
- `DURATION`: Duración en modo constante (por defecto `2m`).
- `LEVELS`: Niveles de concurrencia en modo rampa separados por coma (por defecto `1,5,10,20,40`).
- `HOLD`: Tiempo de permanencia en cada nivel de concurrencia (por defecto `90s`).
- `ENDPOINT`: Endpoint a probar (por defecto `/v1/publications?limit=100`, idéntico a la petición de `/explorar` en el frontend).

**Procedimiento y puntos de medición:**
Dado que los estudiantes no pueden usar `kubectl top` (acceso prohibido `Forbidden` en `metrics.k8s.io`), la observabilidad y los tiempos de reacción del HPA se miden observando los siguientes comandos en terminales paralelas:
- Terminal 1: `kubectl get hpa catalog-hpa -n student-aalarcon -w`
- Terminal 2: `kubectl get pods -n student-aalarcon -l app=catalog -w`

**Puntos de medición temporales:**
- **T0**: Primera vez que la columna `TARGETS` supera el umbral del 60 % de CPU (`kubectl get hpa -w`).
- **T1**: Momento en que aparece el segundo pod de Catalog en el listado de pods.
- **T2**: Momento en que ese segundo pod pasa a estado `1/1 Running` (`kubectl get pods -l app=catalog -w`) y queda listo para recibir tráfico.

#### Resultados de la corrida del 2026-11-01

**1. Tiempos de reacción del HPA (Escalado 1→2 réplicas):**

| Hito | Hora (aprox.) | Evento observado | Estado / Métrica |
|------|---------------|------------------|------------------|
| Inicio escalón 5 VUs | ≈21:43:40 | Inicio de carga de 5 VUs en k6 (deducido) | 1 réplica |
| **T0** | 21:44:03 | Primera detección de sobrecarga en HPA | CPU 78 % / 60 % (umbral superado) |
| **T1** | 21:44:03 | Creación del segundo Pod de Catalog | Pod `catalog-...-ntp2q` en `Pending` |
| — | 21:44:11 | Arranque del contenedor | Pod en `0/1 Running` |
| **T2** | 21:44:22 | Segundo Pod listo para recibir tráfico | Pod en `1/1 Running` (readiness probe OK) |

- **Métricas derivadas:**
  - **T1 − T0**: ≈ 0 s (creación inmediata del Pod tras superar el umbral).
  - **T2 − T1**: 19 s (tiempo de schedule, pull/inicio del contenedor y paso de readiness probe).
  - **Tiempo total de reacción**: ≈ 42 s desde el inicio del escalón de 5 VUs hasta tener la segunda réplica 100 % operativa.
  - *Nota*: Las lecturas de `kubectl get hpa` y `kubectl get pods` presentan una separación de 10 a 20 s y el inicio del escalón fue deducido a partir de los tiempos de k6, por lo que son valores aproximados.

**2. Consumo de CPU por escalón de carga:**
*(Porcentaje respecto al request configurado de 100m, valores aproximados)*

| Nivel de carga (VUs) | Réplicas activas | Uso de CPU observado |
|----------------------|------------------|----------------------|
| 1 VU | 1 | 15 – 18 % |
| 5 VUs | 1 → 2 | 25 % → 78 % (1 réplica) y 27 – 36 % tras escalar (2 réplicas) |
| 10 VUs | 2 | 53 – 66 % |
| 20 VUs | 2 | 66 – 108 % |
| 40 VUs | 2 | 162 – 183 % |

**3. Reducción de réplicas (Scale Down):**
- Al finalizar la prueba, la CPU cayó a **1 %** a las 21:51:17.
- La segunda réplica fue retirada a las 21:56:14 (≈ 5 minutos después), cumpliendo con la ventana de estabilización `scaleDown.stabilizationWindowSeconds: 300` configurada en el HPA para evitar fluctuaciones (*flapping*).

**4. Resumen de resultados k6:**
- **Peticiones totales**: 6.878 solicitudes HTTP.
- **Tasa de error**: 0 % de fallos (`http_req_failed: rate<0.05` cumplido).
- **Latencias**: Mediana de 65 ms, percentil 95 (p95) de 766 ms en toda la corrida, latencia máxima de 2,89 s.
- **Configuración ejecutada**: Endpoint `/v1/publications?limit=100`, rampa con niveles 1, 5, 10, 20 y 40 VUs sosteniendo 90 s por nivel (`MODE=ramp`, `LEVELS=1,5,10,20,40`, `HOLD=90s`).

**5. Observaciones técnicas:**
- **Límite de réplicas**: Con 40 VUs (162–183 % de CPU sobre 2 pods), el algoritmo del HPA habría escalado a ≈ 6 réplicas si no estuviera acotado; se mantuvo en `maxReplicas: 2` para respetar la cuota estricta de memoria del namespace (`student-provisioner-quota`).
- **Comportamiento del Pod en scaleDown**: Uno de los pods terminó con estado `Error` durante la reducción de réplicas (posible falta de manejo de apagado ordenado o *graceful shutdown* ante la señal `SIGTERM`; ocurrió sin impacto de servicio ya que el Pod ya no recibía tráfico; queda registrado como deuda técnica para investigar).
- **Evidencia cruda**: Los registros completos de ejecución (`hpa.txt`, `pods.txt`, `k6.txt`) se encuentran almacenados localmente en el equipo donde se corrió la prueba, fuera del repositorio de control de versiones.

### Evidencia de despliegue (2026-11-01)

Despliegue verificado en el clúster con tag inmutable `20261101-754d95d` correspondiente al commit `754d95d`:

| Microservicio | Imagen | Digest |
|---------------|--------|--------|
| Frontend | `am4roo/allin1-frontend-next:20261101-754d95d` | `sha256:b06094a378fa9f87dfd1e42f5d83d4e732ff8f6b532ceee889a70f336dcb8ff7` |
| IAM | `am4roo/allin1-iam-go:20261101-754d95d` | `sha256:55ea638f8d2ffae695cad6be47aa0a73683085657cc306fe5fe643399c05bb3c` |
| Catalog | `am4roo/allin1-catalog-go:20261101-754d95d` | `sha256:f2c2340ea6b317c91d4488d5cb9f428690e5b0845f5c4f581271c067e6abe82e` |

Estas imágenes fueron desplegadas en el clúster con `kubectl set image`, y los manifiestos de Kubernetes del repositorio (`deployment.yaml` de cada servicio) ya declaran oficialmente estos mismos tags.

### Evidencia de despliegue (2026-11-29 — ALL-186)

Antes de esta ronda, el tag realmente vigente en el clúster `student-aalarcon` para `iam`, `catalog` y `frontend` ya era `20261103-b3dc9ad` (commit `b3dc9ad51c97bccc5bdb8aba8fc44d0449ff7bad`), no `20261101-754d95d`. Tras verificar commits posteriores en `origin/develop` con cambios de núcleo hasta `cb19d14694a9f3525f128a681ca387def1679013`, se construyó, publicó y desplegó el tag inmutable `20261129-cb19d14` (ver runbook en `docs/mvp-deploy/ALL-186-runbook.md`):

| Microservicio | Imagen | Digest |
|---------------|--------|--------|
| Frontend | `am4roo/allin1-frontend-next:20261129-cb19d14` | `sha256:fe73c2f1f0bd3a1c3223ea44a2fdd28e191597d963d8e97334b8fdd39662d147` |
| IAM | `am4roo/allin1-iam-go:20261129-cb19d14` | `sha256:cf1787f7ccfdcf70ca6f82609a10f7234fa67eb115bd99e60048eb4ca332aa91` |
| Catalog | `am4roo/allin1-catalog-go:20261129-cb19d14` | `sha256:765041dedf1df6345d075b39b435c9f063b41a2077d60eac73a9d74103158fd0` |

`orders`, `chat` y `media` permanecen sin desplegar en el clúster por bloqueo de infraestructura dependiente de `ALL-151` (ausencia de `orders-db-config`, `orders-db-secret`, `postgres-orders` y equivalentes).

### Manifiestos de Orders (`backend-go/k8s/orders/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `deployment.yaml` | Deployment `orders` | Microservicio Orders (Go) — puertos 8084 (HTTP) y 50053 (gRPC), imagen `am4roo/allin1-orders-go:TAG_A_DEFINIR` |
| `service.yaml` | Service `orders` | ClusterIP, port 8084 → targetPort 8084 (no expone gRPC externamente, igual que Catalog) |

> **ADVERTENCIA — NO APLICAR AÚN AL CLÚSTER**:
> Los manifiestos están validados únicamente con `kubectl apply --dry-run=client` y `kubectl apply --dry-run=server`. NO deben aplicarse al clúster hasta que se creen las siguientes dependencias en otros tickets:
> 1. ConfigMap `orders-db-config` (`DB_HOST=postgres-orders`, `DB_PORT=5432`, `GRPC_PORT=50053`, `HTTP_PORT=8084`).
> 2. Secret `orders-db-secret` (`DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSLMODE`).
> 3. Base de datos PostgreSQL dedicada `postgres-orders`.
> 4. Imagen construida en Docker Hub sustituyendo el placeholder `TAG_A_DEFINIR` por un tag inmutable `YYYYMMDD-<hash-corto-git>`.
> 5. Rutas `/v1/orders` y `/v1/ordenes` configuradas en el API Gateway Nginx (`backend-go/k8s/gateway/configmap.yaml`) — ya configuradas en el repositorio (pendiente de apply en el clúster).

**Orden de apply para Orders (cuando existan las dependencias):**
```bash
# 1. Secretos de BD (pendiente de crear secret.example.yaml)
kubectl apply -f secret.yaml

# 2. ConfigMap no sensible (pendiente de crear configmap.yaml)
kubectl apply -f configmap.yaml

# 3. Base de datos PostgreSQL (pendiente de crear postgres-orders.yaml)
kubectl apply -f postgres-orders.yaml

# 4. Deployment de Orders (tras build y reemplazo de TAG_A_DEFINIR por tag real)
kubectl apply -f deployment.yaml

# 5. Service interno
kubectl apply -f service.yaml

# 6. Actualización del API Gateway Nginx (enrutar /v1/orders y /v1/ordenes)
kubectl apply -f ../gateway/configmap.yaml
kubectl rollout restart deployment/api-gateway
```

### Manifiestos de Chat (`backend-go/k8s/chat/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `deployment.yaml` | Deployment `chat` | Microservicio Chat (Go) — puertos 8085 (HTTP) y 50054 (gRPC), imagen `am4roo/allin1-chat-go:TAG_A_DEFINIR` |
| `service.yaml` | Service `chat` | ClusterIP, port 8085 → targetPort 8085 (no expone gRPC externamente, igual que Orders y Catalog) |

> **ADVERTENCIA — NO APLICAR AÚN AL CLÚSTER**:
> Los manifiestos están validados únicamente con `kubectl apply --dry-run=client` y sintaxis YAML con PyYAML. NO deben aplicarse al clúster hasta que se creen las siguientes dependencias en otros tickets:
> 1. ConfigMap `chat-db-config` (`DB_HOST=postgres-chat`, `DB_PORT=5432`, `GRPC_PORT=50054`, `HTTP_PORT=8085`).
> 2. Secret `chat-db-secret` (`DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSLMODE`).
> 3. Base de datos PostgreSQL dedicada `postgres-chat`.
> 4. Imagen construida en Docker Hub sustituyendo el placeholder `TAG_A_DEFINIR` por un tag inmutable `YYYYMMDD-<hash-corto-git>`.
> 5. Rutas `/v1/chat/*` y configuración de CORS en el API Gateway Nginx (`backend-go/k8s/gateway/configmap.yaml`) — ya configuradas en el repositorio (pendiente de apply en el clúster).

**Orden de apply para Chat (cuando existan las dependencias):**
```bash
# 1. Secretos de BD (pendiente de crear secret.example.yaml)
kubectl apply -f secret.yaml

# 2. ConfigMap no sensible (pendiente de crear configmap.yaml)
kubectl apply -f configmap.yaml

# 3. Base de datos PostgreSQL (pendiente de crear postgres-chat.yaml)
kubectl apply -f postgres-chat.yaml

# 4. Deployment de Chat (tras build y reemplazo de TAG_A_DEFINIR por tag real)
kubectl apply -f deployment.yaml

# 5. Service interno
kubectl apply -f service.yaml

# 6. Actualización del API Gateway Nginx (enrutar /v1/chat/* y CORS)
kubectl apply -f ../gateway/configmap.yaml
kubectl rollout restart deployment/api-gateway
```

### Manifiestos de Media (`backend-go/k8s/media/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `pvc.yaml` | PersistentVolumeClaim `postgres-media-pvc` | Almacenamiento persistente para PostgreSQL de Media (`media_db`) — 1Gi, ReadWriteOnce (RWO), StorageClass `cinder-ceph` (default) |

> **ADVERTENCIA — NO APLICAR AÚN AL CLÚSTER**:
> En este directorio únicamente existe `pvc.yaml`. NO debe aplicarse al clúster con `kubectl apply` hasta que exista el StatefulSet de `postgres-media` que lo consuma, ya que el StorageClass por defecto (`cinder-ceph`) opera con `WaitForFirstConsumer` (permaneciendo en estado `Pending`) y el namespace `student-aalarcon` cuenta con un límite de 3 PVCs (quedando en 3/3 tras este reclamo).
>
> **Nota sobre persistencia**: El microservicio Media procesa las imágenes en memoria y las sube a Cloudinary; no guarda archivos ni imágenes en disco local. El PVC está destinado exclusivamente a la base de datos PostgreSQL (`media_db`, metadatos de la tabla `media`).
>
> Faltan las siguientes dependencias y manifiestos para completar el despliegue de Media en Kubernetes:
> 1. Base de datos PostgreSQL dedicada `postgres-media` (StatefulSet y Service headless).
> 2. Deployment `media` (microservicio Media Go, puerto HTTP 8083).
> 3. Service `media` (ClusterIP, port 8083).
> 4. ConfigMap `media-db-config` (variables no sensibles: `DB_HOST=postgres-media`, `DB_PORT=5432` y `MEDIA_PORT=8083`).
> 5. Secret `media-db-secret` (`DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSLMODE`) y las credenciales de Cloudinary (`CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`), en este Secret o en uno aparte a definir por el equipo. `JWT_SECRET` se toma de `iam-db-secret`, como en los demás servicios.
> 6. Enrutamiento en el API Gateway Nginx (`backend-go/k8s/gateway/configmap.yaml`) hacia el Service `media:8083`.

### Manifiestos del gateway (`backend-go/k8s/gateway/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `configmap.yaml` | ConfigMap `api-gateway-config` | Configuración Nginx (`default.conf`) |
| `deployment.yaml` | Deployment `api-gateway` | Pod Nginx (nginxinc/nginx-unprivileged:1.27-alpine) |
| `service.yaml` | Service `api-gateway` | ClusterIP, port 80 → targetPort 8080 |
| `ingress.yaml` | Ingress `api-gateway` | Expone el gateway al exterior (host + path /) |

**Orden de apply para el gateway:**
```
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

> **IMPORTANTE**: Aplicar el gateway DESPUÉS de que los Services de los
> microservicios upstream (iam, catalog) ya existan.

### Manifiestos del frontend (`frontend-marketplace/k8s/`)

| Archivo | Recurso | Descripción |
|---------|---------|-------------|
| `deployment.yaml` | Deployment `frontend` | Next.js standalone (puerto 3000) |
| `service.yaml` | Service `frontend` | ClusterIP, port 3000 |
| `ingress.yaml` | Ingress `frontend` | Host: `marketplace-aalarcon.dev.censei.cl` |

**Orden de apply para el frontend:**
```
kubectl apply -f deployment.yaml
kubectl rollout status deployment/frontend
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

> **IMPORTANTE — Variables de BUILD y RUNTIME en el Frontend**:
> 
> 1. **Variables de BUILD (`NEXT_PUBLIC_*`)**:
>    - `NEXT_PUBLIC_API_URL`: URL del API Gateway (IAM: `/v1/auth/*`). Inyectada en build time vía `--build-arg`. En producción: `https://student-aalarcon.dev.censei.cl`.
>    - `NEXT_PUBLIC_CATALOG_API_URL`: URL del catálogo para llamadas del cliente/navegador. Inyectada vía `--build-arg`. En producción: `https://student-aalarcon.dev.censei.cl`.
>    - *Nota*: Están inlineadas en el bundle JS durante `npm run build`. Para cambiarlas es obligatorio reconstruir la imagen Docker.
> 
> 2. **Variable de RUNTIME (`CATALOG_INTERNAL_URL`)**:
>    - `CATALOG_INTERNAL_URL`: URL interna dentro de la red del cluster Kubernetes (`http://catalog:8082` provisional).
>    - Inyectada en la sección `env` del [deployment.yaml](file:///c:/Users/Amaroo/Desktop/Universidad/3er%20a%C3%B1o/2do%20semestre/Integra%203/Allin1_Taller_de_integracion_III/frontend-marketplace/k8s/deployment.yaml). La consumen los Server Components (como `src/app/page.tsx`) en el servidor Node.js sin salir a Internet ni verse afectados por certificados TLS autofirmados.
> 
> 3. **Guarda obligatoria en Dockerfile**:
>    - Antes de `npm run build`, el Dockerfile ejecuta:
>      `RUN test -n "$NEXT_PUBLIC_API_URL" && test -n "$NEXT_PUBLIC_CATALOG_API_URL" || (echo "ERROR: faltan build-args NEXT_PUBLIC_*" && exit 1)`
>      evitando builds accidentales sin URLs de producción.
> 
> 4. **Regla "Commit antes de Build"**:
>    - El tag de la imagen se construye con `YYYYMMDD-<hash-corto-git>`. El árbol de trabajo de Git (`git status`) debe estar completamente limpio antes de construir para garantizar trazabilidad exacta entre imagen y commit.
> 
> **Tag vigente desplegado**: `am4roo/allin1-frontend-next:20261101-754d95d`

**Flujo de tráfico del frontend:**
```
Internet
  → marketplace-aalarcon.dev.censei.cl (DNS → proxy.inf.uct.cl)
    → Ingress Controller (nginx del cluster)
      → Service frontend (ClusterIP, port 3000)
        → Pod Next.js (port 3000)
```

### Restricciones del Cluster UCT

- **Dominio**: `*-aalarcon.dev.censei.cl` (impuesto por política de admisión `rke2-edu-ingress-hostname`)
- **Path**: solo `/` permitido por hostname
- **ExternalDNS**: requiere annotation `external-dns.alpha.kubernetes.io/target: proxy.inf.uct.cl`
- **IngressClass**: `nginx`
- **Certificado TLS**: autofirmado por el cluster; los navegadores mostrarán advertencia de seguridad (esperado, ver sección 11)

## 9. Variables de Entorno en Kubernetes

### Variables de IAM (`iam-db-config` / `iam-db-secret`)

| Variable | Fuente K8s | Descripción |
|----------|-----------|-------------|
| `DB_HOST` | ConfigMap `iam-db-config` | Host de PostgreSQL (`postgres-iam`) |
| `DB_PORT` | ConfigMap `iam-db-config` | Puerto de PostgreSQL (`5432`) |
| `DB_USER` | Secret `iam-db-secret` | Usuario de PostgreSQL |
| `DB_PASSWORD` | Secret `iam-db-secret` | Password de PostgreSQL |
| `DB_NAME` | Secret `iam-db-secret` | Nombre de la base de datos (`iam_db`) |
| `DB_SSLMODE` | Secret `iam-db-secret` | Modo SSL (`disable`) |
| `JWT_SECRET` | Secret `iam-db-secret` | Clave para firmar/verificar JWT |

### Variables de Catalog (`catalog-db-config` / `catalog-db-secret`)

| Variable | Fuente K8s | Descripción |
|----------|-----------|-------------|
| `DB_HOST` | ConfigMap `catalog-db-config` | Host de PostgreSQL (`postgres-catalog`) |
| `DB_PORT` | ConfigMap `catalog-db-config` | Puerto de PostgreSQL (`5432`) |
| `GRPC_PORT` | ConfigMap `catalog-db-config` | Puerto del servidor gRPC (`50052`) |
| `HTTP_PORT` | ConfigMap `catalog-db-config` | Puerto del servidor HTTP / gRPC-Gateway (`8082`) |
| `DB_USER` | Secret `catalog-db-secret` | Usuario de PostgreSQL |
| `DB_PASSWORD` | Secret `catalog-db-secret` | Password de PostgreSQL |
| `DB_NAME` | Secret `catalog-db-secret` | Nombre de la base de datos (`catalog_db`) |
| `DB_SSLMODE` | Secret `catalog-db-secret` | Modo SSL (`disable`) |
| `JWT_SECRET` | Secret `iam-db-secret` | Clave JWT compartida desde el secreto de IAM |

### Variables de Orders (`orders-db-config` / `orders-db-secret`) *(ConfigMap y Secret pendientes de crear)*

| Variable | Fuente K8s | Descripción |
|----------|-----------|-------------|
| `DB_HOST` | ConfigMap `orders-db-config` (pendiente) | Host de PostgreSQL (`postgres-orders`) |
| `DB_PORT` | ConfigMap `orders-db-config` (pendiente) | Puerto de PostgreSQL (`5432`) |
| `GRPC_PORT` | ConfigMap `orders-db-config` (pendiente) | Puerto del servidor gRPC (`50053`) |
| `HTTP_PORT` | ConfigMap `orders-db-config` (pendiente) | Puerto del servidor HTTP / gRPC-Gateway (`8084`) |
| `DB_USER` | Secret `orders-db-secret` (pendiente) | Usuario de PostgreSQL |
| `DB_PASSWORD` | Secret `orders-db-secret` (pendiente) | Password de PostgreSQL |
| `DB_NAME` | Secret `orders-db-secret` (pendiente) | Nombre de la base de datos (`orders_db`) |
| `DB_SSLMODE` | Secret `orders-db-secret` (pendiente) | Modo SSL (`disable`) |
| `JWT_SECRET` | Secret `iam-db-secret` | Clave JWT compartida desde el secreto de IAM |

### Variables de Chat (`chat-db-config` / `chat-db-secret`) *(ConfigMap y Secret pendientes de crear)*

| Variable | Fuente K8s | Descripción |
|----------|-----------|-------------|
| `DB_HOST` | ConfigMap `chat-db-config` (pendiente) | Host de PostgreSQL (`postgres-chat`) |
| `DB_PORT` | ConfigMap `chat-db-config` (pendiente) | Puerto de PostgreSQL (`5432`) |
| `GRPC_PORT` | ConfigMap `chat-db-config` (pendiente) | Puerto del servidor gRPC (`50054`) |
| `HTTP_PORT` | ConfigMap `chat-db-config` (pendiente) | Puerto del servidor HTTP / gRPC-Gateway (`8085`) |
| `DB_USER` | Secret `chat-db-secret` (pendiente) | Usuario de PostgreSQL |
| `DB_PASSWORD` | Secret `chat-db-secret` (pendiente) | Password de PostgreSQL |
| `DB_NAME` | Secret `chat-db-secret` (pendiente) | Nombre de la base de datos (`chat_db`) |
| `DB_SSLMODE` | Secret `chat-db-secret` (pendiente) | Modo SSL (`disable`) |
| `JWT_SECRET` | Secret `iam-db-secret` | Clave JWT compartida desde el secreto de IAM |

## 10. Seguridad — Reglas del Repo

- `secret.yaml` está en `.gitignore` — NUNCA versionar secretos reales
- Solo se versiona `secret.example.yaml` con valores placeholder
- `.env` está en `.gitignore` — solo `.env.example` se versiona

## 11. CORS

CORS se maneja a nivel del **API Gateway Nginx** (`backend-go/k8s/gateway/configmap.yaml`).
Los bloques `location` (`/v1/auth/`, `/v1/publications`, `/v1/categories`, `/v1/orders`, `/v1/ordenes` y `/v1/chat`) responden preflight `OPTIONS` directamente (204) y añaden
headers `Access-Control-Allow-*` en las respuestas proxy.

- **Origen permitido**: `https://marketplace-aalarcon.dev.censei.cl` (vía `$cors_origin`)
- **Métodos**:
  - `GET, POST, PUT, DELETE, OPTIONS` (bloques IAM y Catalog)
  - `GET, POST, PUT, PATCH, DELETE, OPTIONS` (bloques Orders y Chat, necesario para actualización de estado de órdenes y lectura de chats)
- **Headers**: `Content-Type, Authorization`
- **Credentials**: `true`

> Si se agrega un nuevo frontend o se cambia el dominio, actualizar `$cors_origin` en el ConfigMap
> y hacer `kubectl rollout restart deployment/api-gateway`.

## 12. Deuda Técnica Documentada

| Deuda | Archivo(s) afectado(s) | Acción requerida |
|-------|----------------------|------------------|
| ~~Catalog aún no desplegado~~ | ~~`backend-go/k8s/gateway/configmap.yaml`~~ | ✅ Resuelto — Manifiestos creados en `k8s/catalog/` y rutas `/v1/publications` y `/v1/categories` enrutadas en Nginx hacia `catalog:8082` |
| ~~CORS no configurado en el gateway~~ | ~~`backend-go/k8s/gateway/configmap.yaml`~~ | ✅ Resuelto — CORS inyectado en Nginx para `marketplace-aalarcon.dev.censei.cl` |
| TLS autofirmado | `backend-go/k8s/gateway/ingress.yaml`, `frontend-marketplace/k8s/ingress.yaml` | Agregar sección `tls` cuando el cluster tenga cert-manager. Mientras tanto, los navegadores mostrarán advertencia de certificado |
| Fallback JWT inseguro | `internal/service/auth_service.go`, `internal/middleware/jwt_interceptor.go`, `internal/middleware/jwt_http.go` | ⚠️ Verificado (ALL-127, 2026-11-11): sigue usando `"super-secret-key-development-only"` en 3 archivos si `JWT_SECRET` está vacía. Comentario engañoso "Fallback seguro" corregido a "fallback INSEGURO". Pendiente: decidir panic vs log.Fatal vs warning |
| Ramas sin DB en Register y Login | `internal/service/auth_service.go` | Con conexión a DB: Login consulta el usuario, verifica la contraseña con bcrypt y emite un JWT real. GetProfile lee el usuario y el perfil mediante GORM a partir de la identidad entregada por el interceptor JWT. Sin conexión a DB: Register asigna ID 1 sin persistir, y Login asigna ID 1 sin verificar credenciales (después de validar el formato de entrada). GetProfile devuelve codes.Internal si intenta leer sin conexión disponible. La validación de punta a punta de la HDU #238 queda pendiente de confirmar. |
| Media microservice | `backend-go/cmd/media/` | Implementado; faltan manifiestos K8s |
| CORS del Go sigue con localhost | `backend-go/cmd/iam/main.go` | ⚠️ Verificado (ALL-127, 2026-11-11): `AllowedOrigins` sigue siendo `["http://localhost:3000", "http://localhost:3001"]` (línea 89). CORS de producción se maneja en Nginx gateway; si se elimina el gateway habría que parametrizar los orígenes |
| ~~Tag `latest` en iam~~ | ~~`backend-go/k8s/iam/deployment.yaml`~~ | ✅ Resuelto — Migrado a tag único `20261006-5cdbdee` con `imagePullPolicy: IfNotPresent` |
| `catalog.exe` commiteado en repo | `backend-go/catalog.exe` | Eliminar ejecutable de Windows del control de versiones y verificar regla en `.gitignore` |
| Cookies con sameSite/expiración inconsistentes | `frontend-marketplace/src/lib/authCookies.ts`, `login-form.tsx`, `useAuthStore.ts` | `authCookies` usa `sameSite: 'strict'` (1 día de expiración) mientras `login-form` usa `document.cookie` con `SameSite=Lax` (7 días). Centralizar y homogeneizar atributos de cookies de sesión |
| Dos clientes HTTP en el frontend | `src/lib/axios.ts` y `src/lib/apiClient.ts` | Consolidar en un solo cliente para evitar inconsistencias de baseURL |
| ~~Catalog no valida JWT~~ | ~~`backend-go/cmd/catalog/main.go`~~ | ✅ Resuelto — Interceptor JWT registrado en Catalog; CreatePublication exige token y toma id_usuario_vendedor del contexto (spoofing corregido, commit d0b1f3e) |
| Exclusión de nodo agent-02 (nodeAffinity) | `backend-go/k8s/catalog/postgres-catalog.yaml` | Attach de volúmenes Cinder falla en `rke2-estudiantes-agent-02` (`FailedAttachVolume: "already attached to instances"`). Se agregó `nodeAffinity` con `NotIn` para excluir dicho nodo temporalmente; remover cuando el administrador del cluster lo resuelva |
| Manifiestos de Orders con dependencias pendientes | `backend-go/k8s/orders/` | Faltan `orders-db-config`, `orders-db-secret`, `postgres-orders` y reemplazo de `TAG_A_DEFINIR` por tag real antes de aplicar al clúster |
| ~~Rutas de Orders y Chat no enrutadas en gateway~~ | ~~`backend-go/k8s/gateway/configmap.yaml`~~ | ✅ Resuelto — Rutas `/v1/orders`, `/v1/ordenes` y `/v1/chat` configuradas con CORS (incluyendo `PATCH`) en `configmap.yaml` usando `proxy_pass` por variable + resolver (`CoreDNS`); devuelve 502/503 hasta que los Services existan en el clúster |
| ~~Chat sin manifiestos K8s (Deployment/Service)~~ | ~~`backend-go/k8s/chat/`~~ | ✅ Resuelto — Creados `deployment.yaml` y `service.yaml` en `k8s/chat/` |
| Manifiestos de Chat con dependencias pendientes | `backend-go/k8s/chat/` | Faltan `chat-db-config`, `chat-db-secret`, `postgres-chat` y reemplazo de `TAG_A_DEFINIR` por tag real antes de aplicar al clúster |
| Puertos y motor de base de datos de Chat | `backend-go/Dockerfile.chat`, `cmd/chat/main.go`, `docker-compose.yml` | Puertos 8085 (HTTP) y 50054 (gRPC) y motor PostgreSQL asumidos/adoptados en código; confirmar estabilidad y requerimientos definitivos al desplegar |
| orders y chat sin healthcheck en Compose | `docker-compose.yml` | Imágenes basadas en `scratch` no cuentan con shell ni `wget`; reintroducir healthcheck cuando los servicios expongan `/healthz` y se añada un mecanismo de auto-chequeo |
| wait-ports.js no verifica puertos de nuevos servicios | `scripts/wait-ports.js` | El script solo espera 5433, 5434, 8081, 8082 y 3000; no incluye 5435 (Media), 5436 (Chat DB), 5437 (Orders DB), 8083 (Media), 8084 (Orders) ni 8085 (Chat) porque los servicios son opcionales por perfil |
| Inconsistencia de scopes en GitFlow | `README.md` | `README.md` no lista `orders` ni `media` dentro de los scopes de GitFlow (`iam`, `catalog`, `chat`, etc.), pero la rama de #281 utilizó el scope `orders` por decisión del equipo |
| Alineación de puertos de base de datos del host | `docker-compose.yml`, `PROJECT_STRUCTURE.md` | Puerto host de `postgres_orders` se reasignó a `5437` para resolver colisión con `postgres_media` (`5435`); mantener `PROJECT_STRUCTURE.md` sincronizado |
| Media sin manifiestos K8s completos | `backend-go/k8s/media/` | Solo existe `pvc.yaml` (`postgres-media-pvc`); faltan `postgres-media` (StatefulSet y Service), `deployment.yaml`, `service.yaml`, `configmap.yaml` y `secret.yaml` |
| Cuota del namespace al límite (estado al 2026-10-19) | Clúster K8s (`student-provisioner-quota`) | Tras ALL-122 la memoria ya no está al 100 % (con 1 réplica de Catalog: requests 832Mi/1088Mi y limits 2112Mi/2624Mi); PVC en el clúster al 2026-11-01: 2/3 usados (Orders y Chat necesitarán PVC propio para su PostgreSQL) |
| Discrepancia alcance ALL-120 (persistencia de imágenes) | `backend-go/k8s/media/pvc.yaml`, `cmd/media/` | El ticket ALL-120 menciona "persistencia de imágenes", pero las imágenes van a Cloudinary; el PVC cubre exclusivamente la base de datos de Media (`media_db`) |
| `scripts/gen-env.js` no genera `POSTGRES_PASSWORD_MEDIA` ni variables de Cloudinary | `scripts/gen-env.js`, `docker-compose.yml` | `docker compose up` completo (sin perfiles) falla en `postgres_media` porque las variables no se generan automáticamente; deben agregarse a mano en `.env` |
| Margen de cuota de memoria del namespace tras ALL-122 | Clúster K8s (`student-provisioner-quota`) | Quedan ~192Mi de requests y ~256Mi de limits libres; cualquier servicio nuevo requiere ampliar la cuota con el administrador del clúster o aplicar más recortes |
| HPA depende de Metrics Server en el clúster | `backend-go/k8s/catalog/hpa.yaml` | Si el Metrics Server deja de estar disponible en el clúster, el HPA no puede calcular `averageUtilization` y mantendrá las réplicas actuales sin escalar ni reducir |

## 13. GitFlow y Branching

<!-- TODO: documentar políticas de ramas, ver README.md -->

## 14. CI/CD (GitHub Actions)

El workflow `backend-go-ci.yml` ejecuta `make install-deps` y `make generate`,
lo que instala `protoc-gen-openapiv2` y genera los archivos Swagger JSON en
`api/openapi/` automáticamente junto con el código gRPC/Gateway.

El workflow `lint.yml` restringe su ejecución (mediante filtro `paths`) a cambios
dentro de `frontend-marketplace/**` y el propio archivo `.github/workflows/lint.yml`.
