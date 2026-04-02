# Guía de Despliegue en Google Cloud Platform (GCP) para Simplika

Esta guía detalla los pasos manuales necesarios **una sola vez** antes de poder aprovisionar la infraestructura con Terraform y desplegar automáticamente con GitHub Actions.

## 1. Preparar Google Cloud Platform

1. **Crear un Proyecto en GCP:**
   - Ve a la [Consola de GCP](https://console.cloud.google.com/).
   - Crea un proyecto nuevo (ej. `simplika-production`).
   - Copia el **Project ID**. Lo necesitarás.
   - **IMPORTANTE:** Asegúrate de tener una cuenta de facturación activa vinculada a ese proyecto.

2. **Crear Service Account para Terraform y GitHub Actions:**
   - Ve a IAM y administración > Cuentas de servicio.
   - Crea una cuenta llamada `github-actions-deployer`.
   - Asígnale los siguientes roles:
     - Administrador de Cloud Run
     - Administrador de Cloud SQL
     - Administrador de Cloud Storage (Opcional, si guardas estado de Terraform allí)
     - Administrador de Artifact Registry
     - Usuario de Cuenta de Servicio
     - Administrador de IAM (Solo necesario si vas a crear más políticas desde Terraform)
     - Editor (Para simplificar, en vez de los anteriores puedes asignar Editor al principio).
   - CREA UNA CLAVE (JSON) para esta cuenta de servicio y descárgala. **¡No la compartas!**

## 2. Ejecutar Terraform por primera vez

Terraform creará el registro de contenedores, la base de datos PostgreSQL y los servicios Cloud Run (con imágenes base).

**A. Autenticación Local (Obligatorio la primera vez)**
Antes de ejecutar Terraform, tu terminal necesita permisos para interactuar con tu proyecto de GCP. Tienes dos opciones:

*Opción 1: Usando gcloud CLI (Recomendado si lo tienes instalado)*
Ejecuta esto en tu terminal y sigue los pasos en el navegador para iniciar sesión con tu cuenta de Google:
```bash
gcloud auth application-default login
```

*Opción 2: Usando el JSON de tu Service Account (El mismo que descargaste en el Paso 1)*
Define una variable de entorno en tu terminal apuntando a ese archivo JSON:
```bash
# En Linux/macOS
export GOOGLE_APPLICATION_CREDENTIALS="/ruta/absoluta/a/tu/archivo-key.json"

# En Windows (PowerShell)
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\ruta\absoluta\a\tu\archivo-key.json"
```

**B. Despliegue de Infraestructura**
1. Abre una terminal y ve al directorio `terraform`:
   ```bash
   cd terraform
   ```
2. Inicia Terraform:
   ```bash
   terraform init
   ```
3. Crea la infraestructura:
   ```bash
   terraform apply
   ```
   *Te pedirá el ID del proyecto y la contraseña que quieres asignarle a la base de datos. Anota esta contraseña.*

## 3. Configurar GitHub Actions

Como tus proyectos están en **repositorios separados**, debes configurar los secretos en cada uno según corresponda:

### En el repositorio `simplika-backend`:
Este repositorio contiene la lógica de la API y el Scraper.
1. Ve a tu repositorio en GitHub > **Settings** > **Secrets and variables** > **Actions**.
2. Añade los siguientes `Repository secrets`:
   - `GCP_PROJECT_ID`: El ID de tu proyecto de GCP (ej. `simplika-production`).
   - `GCP_CREDENTIALS`: El contenido íntegro del archivo JSON de tu llave Service Account.

### En el repositorio `simplika-frontend`: (Cloud Run)
Este repositorio contiene la SPA y ahora se despliega también a Cloud Run.
1. Ve a tu repositorio en GitHub > **Settings** > **Secrets and variables** > **Actions**.
2. Añade exactamente los mismos `Repository secrets` que en el backend:
   - `GCP_PROJECT_ID`: El ID de tu proyecto de GCP (ej. `simplika-production`).
   - `GCP_CREDENTIALS`: El mismo JSON de tu Service Account.

## 4. Desplegar

Cada vez que hagas un `git push` a las ramas configuradas (`main` o `develop`), GitHub Actions se activará:

**En el Backend:**
- Construirá y subirá a Artifact Registry las imágenes del Backend y el Worker.
- Actualizará el servicio `simplika-backend` en Cloud Run y el Job de Scraping.

**En el Frontend:**
- Consultará dinámicamente cuál es la URL pública que Google Cloud le ha dado a tu Backend.
- Inyectará esa URL construyendo la imagen del Frontend con `--build-arg VITE_API_URL`.
- Desplegará tu Frontend final en Cloud Run.

## Servicios Adicionales en esta Configuración
- **Cloud Memorystore (Redis)**: Se ha incluido una instancia básica para caché y colas.
- **Cloud Run Job**: Específicamente para tareas de web scraping pesadas.
- **Cloud Storage**: Bucket creado para assets.
- **Cloud Run Clásico (Frontend)**: Desplegamos la SPA en Cloud Run porque es 100% compatible con tu `Dockerfile` estático, a diferencia de otras opciones más restrictivas centradas en SSR.
