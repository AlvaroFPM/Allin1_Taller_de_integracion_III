# Runbook de Verificación y Despliegue MVP — ALL-186

## 1. Candidata y Trazabilidad

- **Rama de trabajo**: `chore/186-infra-mvp-desplegar-candidata`
- **Tag vigente previo en el clúster**: `20261103-b3dc9ad` (`b3dc9ad51c97bccc5bdb8aba8fc44d0449ff7bad`, PR #317, 2026-11-02).
- **Candidata elegida (`origin/develop` HEAD)**: `cb19d14694a9f3525f128a681ca387def1679013` (`cb19d14`, Merge PR #372, 2026-11-28).
- **Justificación**: Entre `b3dc9ad` y `cb19d14` existen commits posteriores en `origin/develop` que modifican el núcleo funcional (IAM/perfil público, Catalog/región/imágenes de publicación, Frontend de contratación/órdenes/perfil, eliminación de `backend-microservices`), por lo que correspondió reconstruir y redesplegar `iam`, `catalog` y `frontend` con el tag `20261129-cb19d14`. Los últimos commits tras PR #370 (`a532a50`, `6008edc`, `30459ee`, `2e7bd49`, `cb19d14`) corresponden únicamente a documentación.

---

## 2. Resultados de Compilación y Pruebas (sin modificar código fuente)

### Backend Go (`backend-go/`)

| Comando | Resultado | Detalle |
|---------|-----------|---------|
| `go build ./...` | **PASS** | Compilación completa sin errores. |
| `go test -v ./...` | **FAIL (parcial)** | Paquetes en **PASS**: `cmd/chat`, `cmd/media`, `internal/api/chat`, `internal/api/orders` (unitarios), `internal/middleware`, `internal/service/media`.<br>Paquetes sin archivos de test (`[no test files]`): `cmd/catalog`, `cmd/iam`, `cmd/orders`, `internal/api/pb/*`, `internal/database`, `internal/models`, `internal/seed`.<br>**SKIP** en `internal/api/orders` (`TestHTTPGateway_OrdersLifecycle_RealServices`, `TestHTTPGateway_OrdersQueries_DBIntegration`) e `internal/service` (`TestChatAuthorization_Postgres`, `TestIAMIdentityContract`, tests de `Orders` DBIntegration/concurrencia/lifecycle): PostgreSQL local no disponible en `localhost:5433`/`5434`.<br>**FAIL** en `internal/service` (`TestGetProfileByUserID`, `TestUpdateProfileByUserID`, `TestUpdateProfile_UsaElUsuarioDelContexto`, `TestProfileRejectedUpdatePreservesDatabase`, `TestProfileAcceptedUpdateDatabase`, `TestPublicationImagesPersistence`, `TestListPublications`, `TestGetPublication`): requieren PostgreSQL local levantado (`localhost:5434`, `docker-compose up -d postgres_catalog`).<br>**FAIL** en `internal/api/media`: binario temporal bloqueado por directiva de Control de aplicaciones de Windows (`Una directiva de Control de aplicaciones bloqueó este archivo`). |

### Frontend Next.js (`frontend-marketplace/`)

| Comando | Resultado | Detalle |
|---------|-----------|---------|
| `npm ci` | **PASS** | 392 paquetes instalados. |
| `npm run lint` | **PASS** | `eslint .` finalizó con código 0. |
| `npm run build` | **PASS** | Next.js 16.3.3 (Turbopack), TypeScript sin errores, 12/12 páginas estáticas y rutas dinámicas generadas. |

---

## 3. Imágenes Construidas y Digests

Tag inmutable aplicado: `20261129-cb19d14`

| Microservicio | Imagen | Digest |
|---------------|--------|--------|
| IAM | `am4roo/allin1-iam-go:20261129-cb19d14` | `sha256:cf1787f7ccfdcf70ca6f82609a10f7234fa67eb115bd99e60048eb4ca332aa91` |
| Catalog | `am4roo/allin1-catalog-go:20261129-cb19d14` | `sha256:765041dedf1df6345d075b39b435c9f063b41a2077d60eac73a9d74103158fd0` |
| Frontend | `am4roo/allin1-frontend-next:20261129-cb19d14` | `sha256:fe73c2f1f0bd3a1c3223ea44a2fdd28e191597d963d8e97334b8fdd39662d147` |

---

## 4. Estado de Rollout y Recursos en el Clúster (`student-aalarcon`)

- **Deployments actualizados y verificados**:
  - `deployment/iam`: `deployment "iam" successfully rolled out` (`1/1 Running`, req `100m/64Mi`, lim `200m/256Mi`).
  - `deployment/catalog`: `deployment "catalog" successfully rolled out` (`1/1 Running`, req `100m/64Mi`, lim `250m/256Mi`).
  - `deployment/frontend`: `deployment "frontend" successfully rolled out` (`1/1 Running`, req `100m/128Mi`, lim `500m/512Mi`).
- **Servicios base existentes**:
  - `deployment/api-gateway`: `1/1 Running` (req `25m/64Mi`, lim `100m/64Mi`).
  - `statefulset/postgres-iam`: `1/1 Running` (PVC `postgres-iam-pvc`, `1Gi`).
  - `statefulset/postgres-catalog`: `1/1 Running` (PVC `postgres-catalog-pvc`, `1Gi`).
  - `horizontalpodautoscaler/catalog-hpa`: min 1, max 2, target CPU 60%.
- **Servicios NO desplegados**: `orders`, `chat`, `media` (no existen pods, deployments, configmaps, secrets ni statefulsets asociados en el namespace).

---

## 5. Verificación Funcional contra la Entrada Pública Real

Endpoints públicos probados: `https://marketplace-aalarcon.dev.censei.cl` y `https://student-aalarcon.dev.censei.cl`.

> **Nota TLS en Windows**: El certificado TLS presentado por `dev.censei.cl` arroja `SEC_E_UNTRUSTED_ROOT` en el almacén raíz de Windows (`curl.exe` sin `-k` e `Invoke-WebRequest` fallan en validación de cadena). Las pruebas HTTP funcionales se ejecutaron con `curl.exe -k` contra el ingress público real.

| Caso | Endpoint / Flujo | Resultado | Evidencia |
|------|------------------|-----------|-----------|
| Frontend público | `GET https://marketplace-aalarcon.dev.censei.cl` | **PASS** | HTTP `200`. |
| Registro real (IAM) | `POST /v1/auth/register` | **PASS** | HTTP `200`, `userId: "35"`, `"Usuario registrado exitosamente"`, JWT real devuelto. |
| Login real (IAM) | `POST /v1/auth/login` | **PASS** | HTTP `200`, `"Login exitoso"`, JWT real de 3 segmentos (`eyJhbGciOiJIUzI1NiIs...`, no `mock-jwt-token`). |
| Listar publicaciones (Catalog) | `GET /v1/publications?limit=3` | **PASS** | HTTP `200`, `totalRecords: "59"` desde PostgreSQL real. |
| Crear publicación (Catalog) | `POST /v1/publications` (con JWT) | **PASS** | HTTP `200`, `idPublicacion: 62`, `idUsuarioVendedor: 35`, `region: "RM"`, `ciudad: "Santiago"`. |
| Persistencia de publicación | `GET /v1/publications/62` | **PASS** | HTTP `200`, devuelve `idPublicacion: 62` persistida en PostgreSQL. |
| Orders | `GET /v1/orders` | **NO DESPLEGADO** | HTTP `502` (ruta configurada en gateway, sin pod/service `orders`). |
| Media | `GET /v1/media/upload` | **NO DESPLEGADO** | HTTP `404` (sin despliegue ni ruta activa). |
| Chat | `GET /v1/chat/conversations` | **NO DESPLEGADO (502)** | HTTP `502` (sin pod/service `chat` desplegado). |

---

## 6. Procedimiento de Arranque / Redespliegue

Desde la raíz del repositorio en PowerShell, con el working tree limpio (`git status`):

```powershell
# 1. Build de imágenes con tag inmutable YYYYMMDD-<hash-corto>
docker build --build-arg SERVICE_PATH=cmd/iam -t am4roo/allin1-iam-go:20261129-cb19d14 -f backend-go/Dockerfile backend-go
docker build --build-arg SERVICE_PATH=cmd/catalog -t am4roo/allin1-catalog-go:20261129-cb19d14 -f backend-go/Dockerfile backend-go
docker build --build-arg NEXT_PUBLIC_API_URL=https://student-aalarcon.dev.censei.cl --build-arg NEXT_PUBLIC_CATALOG_API_URL=https://student-aalarcon.dev.censei.cl -t am4roo/allin1-frontend-next:20261129-cb19d14 -f frontend-marketplace/Dockerfile frontend-marketplace

# 2. Push a Docker Hub
docker push am4roo/allin1-iam-go:20261129-cb19d14
docker push am4roo/allin1-catalog-go:20261129-cb19d14
docker push am4roo/allin1-frontend-next:20261129-cb19d14

# 3. Actualización de deployments y verificación de rollout
kubectl set image deployment/iam iam=am4roo/allin1-iam-go:20261129-cb19d14 -n student-aalarcon
kubectl set image deployment/catalog catalog=am4roo/allin1-catalog-go:20261129-cb19d14 -n student-aalarcon
kubectl set image deployment/frontend frontend=am4roo/allin1-frontend-next:20261129-cb19d14 -n student-aalarcon

kubectl rollout status deployment/iam -n student-aalarcon
kubectl rollout status deployment/catalog -n student-aalarcon
kubectl rollout status deployment/frontend -n student-aalarcon
```

---

## 7. Procedimiento de Reversión

Para revertir de inmediato al estado previo al despliegue (`20261103-b3dc9ad`), o al tag anterior documentado (`20261101-754d95d`):

```powershell
# Opción A: Rollout undo inmediato al ReplicaSet anterior (20261103-b3dc9ad)
kubectl rollout undo deployment/iam -n student-aalarcon
kubectl rollout undo deployment/catalog -n student-aalarcon
kubectl rollout undo deployment/frontend -n student-aalarcon

# Opción B: Fijar explícitamente el tag anterior conocido (20261103-b3dc9ad o 20261101-754d95d)
kubectl set image deployment/iam iam=am4roo/allin1-iam-go:20261103-b3dc9ad -n student-aalarcon
kubectl set image deployment/catalog catalog=am4roo/allin1-catalog-go:20261103-b3dc9ad -n student-aalarcon
kubectl set image deployment/frontend frontend=am4roo/allin1-frontend-next:20261103-b3dc9ad -n student-aalarcon

kubectl rollout status deployment/iam -n student-aalarcon
kubectl rollout status deployment/catalog -n student-aalarcon
kubectl rollout status deployment/frontend -n student-aalarcon
```

---

## 8. Bloqueos Verificables antes del 25/11

1. **Dependencia de infraestructura `ALL-151` para `orders`, `chat` y `media`**:
   - Verificado con `kubectl get configmap,secret,statefulset,deployment,pvc -n student-aalarcon`: no existen `orders-db-config`, `orders-db-secret`, `postgres-orders`, ni sus equivalentes para `chat` y `media`.
   - Impacto: `orders` (`/v1/orders` -> HTTP `502`), `chat` (`/v1/chat/conversations` -> HTTP `502`) y `media` (`/v1/media/upload` -> HTTP `404`) permanecen sin desplegar hasta que `ALL-151` aprovisione las bases de datos, secrets y configmaps en el clúster.
2. **Pruebas de integración Go en entorno local Windows**:
   - `internal/service` requiere instancias locales de PostgreSQL (`5433`/`5434`) para validar tests de persistencia sin fallo.
   - `internal/api/media` requiere excepción o ejecución fuera de `%TEMP%` debido al bloqueo de Control de aplicaciones de Windows sobre `media.test.exe`.
3. **Certificado TLS de `dev.censei.cl` no confiable en almacén raíz de Windows**:
   - Clientes estrictos en Windows (`Invoke-RestMethod` / `curl.exe` sin `-k`) rechazan la cadena TLS (`SEC_E_UNTRUSTED_ROOT`); verificar renovación/cadena intermedia del Ingress antes de la entrega final.
