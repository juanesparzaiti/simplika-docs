# Informe de Estrategia de Despliegue en la Nube - Simplika (Fase MVP)

## 1. Contexto y Arquitectura Actual

El proyecto Simplika actualmente cuenta con una arquitectura moderna contenerizada (Docker) que se divide en los siguientes componentes fundamentales:

1.  **Frontend**: Aplicación estática (Vite/Vue/React) que consume el backend.
2.  **Backend**: API principal que sirve las peticiones de los usuarios.
3.  **Base de Datos y Caché**: PostgreSQL (persistencia estructural) y Redis (para caché y paso de mensajes a tareas asíncronas).
4.  **Worker Asíncrono**: Subsistema basado en Celery encargado de tareas de fondo pesadas, específicamente **Web Scraping**.

**El Reto Principal (El "Handicap" del Worker):**
El proceso de scraping, que a menudo requiere levantar navegadores "headless" (sin interfaz gráfica), consume muchísima memoria RAM y CPU de forma sostenida a lo largo del tiempo. Las plataformas *Serverless* puras (que facturan por el segundo exacto de uso de RAM/CPU) pueden resultar económicamente inviables para este componente específico si el volumen de scraping es alto o continuo.

---

## 2. Alternativas de Despliegue Evaluadas

Se presentan tres escenarios estratégicos para el despliegue del MVP, ordenados de menor a mayor responsabilidad de administración por parte de nuestro equipo.

### Opción A: 100% Cloud Administrado (Serverless / PaaS)
Esta estrategia busca **cero mantenimiento operativo**. En este caso, toda la infraestructura es gestionada directamente por los proveedores Cloud. Escala automáticamente ante picos de demanda y se reduce a cero si no hay uso.

**Mapeo de Servicios por Proveedor Cloud:**

| Componente | Google Cloud Platform (GCP) | Microsoft Azure | Amazon Web Services (AWS) | DigitalOcean (PaaS) |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend** | Cloud Storage + CDN / Firebase | Azure Static Web Apps | AWS S3 + CloudFront | App Platform (Static) |
| **Backend** | Cloud Run (Serverless) | Azure Container Apps | AWS ECS Fargate / AppRunner | App Platform (Service) |
| **Base de Datos** | Cloud SQL for PostgreSQL | Azure Database for PostgreSQL | Amazon RDS | Managed Databases |
| **Redis** | Memorystore | Azure Cache for Redis | Amazon ElastiCache | Managed Redis |
| **Worker (Scraping)**| Cloud Run (Jobs) | Azure Container Instances | AWS ECS Fargate | App Platform (Worker) |
| **Registro Imágenes**| Artifact Registry | Azure Container Registry (ACR)| Amazon ECR | Container Registry |

* **Ventajas**: Cero mantenimiento del sistema operativo, altísima seguridad corporativa, integración continua (CI/CD) limpia.
* **Inconvenientes**: **Altísimo coste de ejecución del Worker**. Un navegador *headless* fácilmente pedirá 1GB-2GB de RAM por contenedor. Mantener componentes de scraping ejecutándose durante horas en Fargate o Cloud Run en modo *Serverless* disparará la factura a cientos de euros muy rápido. Además, las DBs *Managed* y Redis de las nubes grandes (AWS/GCP/Azure) no bajan de 15€-30€ mensuales por nodo básico.

### Opción B: Arquitectura Híbrida (Cloud Público + Servidor Dedicado/VPS)
Esta opción busca **lo mejor de ambos mundos**: la estabilidad intocable para nuestros usuarios finales (Frontend y Backend en servicios autogestionados) y el control absoluto del gasto computacional para las tareas de fuerza bruta (Scraping).

1.  **En Cloud Público Administrado (GCP / AWS / DigitalOcean PaaS):**
    *   **Frontend**: Alojado de forma casi gratuita y estática en CDN.
    *   **Backend (API)**: Alojado en Serverless (ej. Google Cloud Run). Nos aseguramos de que el cliente final siempre tenga respuesta inmediata sin importar la carga.
    *   **PostgreSQL**: Servicio gestionado por seguridad de los datos empresariales.
2.  **En Servidor Virtual Privado (VPS de OVH o DigitalOcean Droplet):**
    *   **Worker de Celery + Nodos de Scraping**: Se contrata una máquina virtual con mucha memoria RAM (ej. 8GB RAM en OVH por ~10€-15€/mes). En esta máquina ejecutamos 24/7 los contenedores de scraping. Da igual cuánto consuman o cuánto tiempo tarden, **la factura mensual está fijada y es súper barata**.
    *   **Redis**: Opcionalmente, alojado aquí mismo para ahorrarnos el coste de un Redis administrado.

* **Riesgos de esta opción**: Configurar correctamente la seguridad de red para que la Máquina Virtual hable con seguridad con la base de datos alojada en el Cloud sin quedar expuesta al público.

### Opción C: 100% "Self-Hosted" (IaaS en Máquina Virtual Única)
Consiste en contratar una única máquina potente (VPS en OVH o *Droplet* en DigitalOcean, ej. 4 vCores, 8GB RAM por ~15€ - 25€ / mes) e instalar absolutamente todo allí usando nuestro actual `docker-compose.yml`.

* **Ventajas Indiscutibles**: Es **literalmente imbatible en precio/potencia**. Nos da el máximo ancho de banda y la computación es nuestra. El paso desde el entorno local de desarrollo a producción es directo.
* **El Gran "Contra" - Riesgos y Responsabilidades Adicionales**:
    Al no tener respaldo administrado, el equipo técnico debe montar por su cuenta:
    1.  **Backups Automáticos DB**: Hay que crear un un script (ej. *Cron* diario) que haga un *dump* de PostgreSQL y lo suba a un AWS S3 o GCP Storage seguro por si el servidor físico de OVH/DO se quema.
    2.  **Gestión de Logs**: Si un contenedor se llena de *logs*, el disco se quedará al 100% y caerá el sistema. Hay que configurar límites de *logs* en Docker (`log-opt`) y opcionalmente un stack tipo ELK (Elasticsearch/Kibana) si hay presupuesto de tiempo, aunque para MVP basta con la rotación de logs.
    3.  **Renovación de Certificados SSL**: Habría que configurar un *Reverse Proxy* (Nginx o Traefik) con Certbot para renovar el HTTPS gratuitamente cada 3 meses automáticamente.
    4.  **Monitorización y Alertas de Caídas (Uptime)**: Tendríamos que enchufar un servicio gratuito como *UptimeRobot* que golpee a la API cada 5 minutos y nos devuelva un aviso al email/Slack si el VPS se ha reiniciado, ya que nadie de AWS/GCP levantará nuestros contenedores por nosotros si la máquina se cae de madrugada.
    5.  **Actualizaciones**: Tenemos que entrar periódicamente a hacer `apt-get upgrade` del Ubuntu base para subsanar agujeros de seguridad.

---

## 3. Resumen Ejecutivo (Matriz Comparativa)

| Característica | 100% Serverless (GCP/AWS/Azure) | Híbrido (Serverless + VPS OVH/DO) | 100% VPS Self-Hosted (OVH/DO) |
| :--- | :--- | :--- | :--- |
| **Coste Económico Estimado** | $$$ (Muy caro si el scraping es intensivo) | $$ (Medio-Bajo, muy equilibrado) | $ (Extremadamente barato) |
| **Tiempo de Despliegue Técnico** | Medio (Infraestructura as Code) | Alto (Dos entornos, Redes complejas) | Bajo (Docker-compose directo) |
| **Escalabilidad** | Infinita y automática | Automática en API, manual en Scraping | Nula (Requiere migrar a máquina mayor)|
| **Seguridad por defecto** | Altísima de fábrica | Alta | Baja (Depende de nosotros el firewall y SSL)|
| **Backups y Mantenimiento** | Totalmente automáticos e invisibles | Automáticos en Web, manuales en Worker | 100% Responsabilidad del equipo |

---

## 4. Estimación de Costes Mensuales (Fase MVP)

A continuación, un desglose aproximado (en estimación conservadora) de **costes mensuales** basado en un tráfico inicial o moderado:

### Opción A: 100% Cloud Administrado (Ejemplo en GCP / AWS)
*   **Registro de Imágenes**: ~0.50€ - 2€ (Se paga solo por los GB almacenados).
*   **Frontend**: ~0€ (Las capas gratuitas de GCP Cloud Storage, Firebase o AWS S3 suelen cubrir el MVP sobradamente).
*   **Backend (API en Serverless)**: ~0€ - 5€ (Cloud Run o Lambda tienen un volumen enorme gratuito al mes; para un MVP suele costar cero).
*   **Base de Datos Gestionada**: ~15€ - 30€ (Una instancia básica como `db-f1-micro` en GCP o `db.t3.micro` en AWS).
*   **Caché Gestionada (Redis)**: ~15€ - 20€ (Nodo menor).
*   **Worker de Scraping (Serverless)**: **~50€ a 200€+ mensuales** (Este es el agujero negro del presupuesto. Si asignas 2GB de RAM a un contenedor para el headless browser y el scraping está corriendo varias horas al día buscando, la factura se dispara muy rápido, puesto que facturan el uso ininterrumpido a precio de oro).
*   **Total Estimado Opción A:** **~80€ a 250€+ / mes** (Altamente variable, todo depende del uso real de horas del scraper).

### Opción B: Híbrido (Backend/Frontend/DB Gestionado + Worker en VPS Dedicado)
*   **Registro de Imágenes (GCP/AWS)**: ~0.50€ - 2€.
*   **Frontend + Backend (GCP/AWS)**: ~0€ - 5€.
*   **Base de Datos Gestionada (PostgreSQL en GCP/AWS)**: ~15€ - 30€.
*   **Máquina Virtual Dedicada (VPS Worker)**: ~10€ - 15€ (Por ejemplo, un Droplet de DigitalOcean Premium Intel de 2 vCPUs / 4GB RAM, o un OVHcloud VPS Comfort de 4 vCores / 8GB RAM. Aquí dentro levantas el *worker* Celery y también tu propio *Redis*).
*   **Total Estimado Opción B:** **~30€ a 50€ / mes** (Estable, predecible y la BD principal está a salvo delegada en el proveedor Cloud).

### Opción C: 100% Self-Hosted (Máquina Virtual Única en OVH o DO)
*   **Máquina Virtual Potente**: ~12€ - 24€ (Ej. Droplet 4 vCPUs / 8GB RAM o equivalente en OVH).
*   **Registro de Imágenes**: Se puede usar Docker Hub gratuito (repo público si no hay problema, aunque el código es privado, así que tocaría pagar cuenta Pro ~5€), o usar el Container Registry básico de DigitalOcean (~5€).
*   **Total Estimado Opción C:** **~15€ a 30€ / mes** (El más barato, perdiendo todas las automatizaciones empresariales, por lo que el equipo interno debe gastar su propio tiempo salarial en hacer de *SysAdmins*).

---

## 5. Recomendación Final para Simplika (Estado MVP)

Dado que el proyecto se encuentra en un estado de **MVP (Producto Mínimo Viable)** y considerando el fuerte condicionante económico y computacional del *web scraping*, se recomiendan las siguientes rutas:

**Ruta A (Agilidad Máxima Inicial): "100% VPS Self-Hosted en DigitalOcean u OVH"**.
Para validar en el mercado rápido y sin sangrar presupuesto, alquilar, por ejemplo, un Droplet de DigitalOcean potente con Ubuntu. Invertimos 4-5 horas iniciales en configurar un Nginx (Reverse Proxy) + SSL + Script automático de Backups a S3, y subimos todo el `docker-compose`. Es la apuesta de menor riesgo económico inicial y que aguantará toda la fase experimental del cliente.

**Ruta B (Madurez de la Arquitectura): "El Enfoque Híbrido"**.
Si se asume desde el día uno que el MVP va a tener picos virulentos de tráfico de usuarios reales, se recomienda montar el Backend/Frontend/DB en **Google Cloud Platform o Digital Ocean App Platform**. Y montar única y exclusivamente el Celery+Redis en el VPS de costo fijo. Esto previene que una tarea maliciosa de *scraping* que colapse la CPU le robe los recursos al usuario que está intentando cargar la web principal.
