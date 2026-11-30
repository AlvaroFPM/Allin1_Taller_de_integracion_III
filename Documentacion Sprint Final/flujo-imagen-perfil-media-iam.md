# Flujo de imagen de perfil: interfaz, Media e IAM

**Fecha de corte:** 2026-11-29  
**Código de referencia:** HEAD `2c821ce` (`feat/portada-publicaciones`)  
**Entorno:** Docker Compose local; Media `:8083`, IAM publicado en `:8081` (contenedores: Media/IAM `:8083`/`:8080`).  
**Responsable:** Gustavo. **Revisión coordinada:** Nicolás (relación con MER), pendiente de visto bueno explícito.

Los diagramas principales son [secuencia-imagen-perfil-media-iam.drawio](./secuencia-imagen-perfil-media-iam.drawio) / [SVG](./secuencia-imagen-perfil-media-iam.svg), que muestra el orden temporal, y [componentes-almacenamiento-media-iam.drawio](./componentes-almacenamiento-media-iam.drawio) / [SVG](./componentes-almacenamiento-media-iam.svg), que muestra responsabilidades y persistencia. El diagrama anterior se conserva en [flujo-imagen-perfil-media-iam.drawio](./flujo-imagen-perfil-media-iam.drawio) y [SVG](./flujo-imagen-perfil-media-iam.svg) como antecedente.

## Recorrido real

1. `ProfileEditModal` recibe un `File` desde el selector. Al guardar, llama `uploadMedia(file, 'PERFIL')` antes de guardar los campos del perfil.
2. El cliente envía `POST http://localhost:8083/v1/media/upload` como `multipart/form-data`, con `file`, `tipo=PERFIL` y `Authorization: Bearer`. El navegador genera el `boundary`; el cliente no fija `Content-Type` manualmente.
3. `HTTPAuth` valida la firma y expiración del JWT y extrae `user_id`. Media no consulta IAM durante la subida.
4. `MediaHandler` limita el cuerpo a 5 MiB del archivo más 1 MiB de margen multipart, exige exactamente un archivo y normaliza el tipo.
5. `UploadService` lee el archivo en memoria, valida el contenido real y procesa la imagen. Para `PERFIL`, `MediaService` usa `media/perfil` y un lado mayor de 512 px. JPEG/PNG/WebP se codifican a JPEG con calidad 82; AVIF pasa sin transcodificar.
6. El SDK sube por HTTPS a Cloudinary. El proveedor conserva el asset/binario y devuelve `SecureURL` y `PublicID`.
7. Media inserta en `media_db.media` la referencia: `id_media`, `id_usuario`, `tipo`, `url`, `public_id`, `fecha_creacion`. No guarda el binario y no tiene FK a IAM.
8. Media responde `201` con `{ id, tipo, url, publicId }`. El frontend conserva la URL y llama `PUT http://localhost:8081/v1/auth/profile` con JSON; no envía el archivo a IAM.
9. IAM valida que la URL pertenezca al Cloudinary configurado y guarda `foto_perfil_url` en `iam_db.perfiles`. Luego `GET /v1/auth/profile` y `GET /v1/auth/profile/{id}` devuelven `fotoPerfilUrl`; el navegador carga directamente la URL del proveedor.

## Qué persiste cada componente

| Componente | Persiste | No persiste |
| --- | --- | --- |
| Interfaz | estado temporal del `File` y URL confirmada antes del guardado | no es almacenamiento durable |
| Cloudinary | asset/binario, URL pública y `public_id` del proveedor | no conoce el perfil IAM |
| Media / PostgreSQL | referencia técnica, usuario, tipo, URL, `public_id`, fecha | no guarda bytes ni actualiza `perfiles` |
| IAM / PostgreSQL | `foto_perfil_url` y `portada_url` como datos del perfil | no recibe multipart, no copia binario ni `public_id` |

## Fragmentos esenciales y contratos

- [ProfileEditModal](../frontend-marketplace/src/components/shared/profile-edit-modal.tsx): entrada `File`; método `uploadMedia`, después `onSave`; si falla la subida, conserva la foto actual; si falla IAM, la foto puede haber quedado subida y requiere comprobación antes de reintentar.
- [mediaService.uploadMedia](../frontend-marketplace/src/services/mediaService.ts): construye `FormData`, usa Bearer mediante el cliente autenticado, acepta `201` solo con `id`, `tipo`, `url` y `publicId` válidos; no reintenta automáticamente.
- [MediaHandler.Handle](../backend-go/internal/api/media/media_handler.go): contrato HTTP, autenticación contextual, límite multipart, un `file`, respuesta `201` o errores `400/401/413/503` según etapa.
- [MediaService.Upload](../backend-go/internal/service/media/media_service.go): política por tipo, subida al proveedor y `INSERT` posterior; registra el `public_id` si falla la persistencia.
- [UploadService.ProcessFiles](../backend-go/internal/service/media/upload_service.go): lectura, validación, procesamiento y envío a Cloudinary.
- [ImageProcessor.Process](../backend-go/internal/service/media/processor.go): transformación en memoria; no conoce HTTP, IAM ni la base de datos.
- [AuthService.UpdateProfile](../backend-go/internal/service/auth_service.go): recibe URL, valida prefijo Cloudinary, crea/actualiza `perfiles` y devuelve el perfil.
- [auth.proto](../backend-go/api/proto/auth.proto): `foto_perfil_url` es el campo 10 de `ProfileResponse` y el 6 de `UpdateProfileRequest`; `portada_url` es 12 y 7.

## Fallos y límites honestos

- JWT ausente/inválido: `401`, sin pasar al handler.
- Tipo/cantidad inválidos: `400`; peso sobre el límite: `413`; contenido que no es imagen: `415`/error de formato; BD Media no disponible: `503`.
- Si Cloudinary falla, no se inserta la referencia Media.
- Si Cloudinary funciona y el `INSERT` falla, el asset remoto puede quedar huérfano. No hay limpieza automática ni transacción distribuida.
- Si Media responde `201` y después falla el `PUT` de IAM, Media y Cloudinary ya tienen estado persistido, pero IAM puede conservar la URL anterior. El cliente no reintenta automáticamente.
- La portada de perfil está modelada en IAM, pero no hay selector/flujo equivalente en `ProfileEditModal`; se identifica como pendiente. La rama `PORTADA` sí fue demostrada para portada de publicación y se guarda como `imagenes_urls` en Catalog: no es una actualización de `perfiles.portada_url`.

## Evidencia de validación

La evidencia de [preparacion_media_s2.md](./preparacion_media_s2.md) registra subida autenticada real de PNG sintético, `201`, URL Cloudinary con `HEAD 200`, referencias coincidentes antes/después de reinicios de PostgreSQL/Media, y recorrido de navegador para perfiles. También registra rechazo de texto disfrazado de PNG y archivo de 5 MiB + 1 byte, sin agregar referencias. La prueba de portada de publicación en el mismo documento registra Media `PORTADA`, Catalog `200` y `imagenes_urls` persistidas.

**Implementado:** contratos y código descritos, persistencia separada, URL pública y lectura de perfil.  
**Probado:** pruebas Go/Node y recorridos locales documentados; revisión estática de código.  
**Desplegado:** no se acredita despliegue productivo ni Kubernetes; la evidencia es local Docker Compose.  
**Pendiente:** revisión explícita de Nicolás y flujo de portada de perfil en la interfaz.
