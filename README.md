# Gaceta Universitaria (AWS)
 Proyecto académico de aprendizaje práctico enfocado en explorar y conectar servicios administrados de **Amazon Web Services (AWS)** mediante el desarrollo de una gaceta universitaria.
 ## Servicios de AWS utilizados
 - **Amazon S3:** Almacenamiento de archivos multimedia y hospedaje del frontend estático.
- **Amazon DynamoDB:** Base de datos NoSQL para publicaciones y suscripciones.
- **AWS Lambda:** Lógica serverless para operaciones CRUD, autenticación y generación de URLs firmadas (`agregarNoticia`, `actualizarNoticia`, `eliminarNoticia`, `obtenerNoticias`, `generarURLfirmada`, `suscribirNoticias`, `cognito-auth`).
- **Amazon CloudFront:** Distribución de contenido (CDN) y entrega optimizada.
- **Amazon CloudWatch:** Monitoreo y registro de logs de ejecución.
- **Amazon Cognito:** Autenticación y control de acceso de usuarios.
- **Amazon Bedrock:** Integración exploratoria de capacidades de IA generativa.
 ## Pendiente por implementar
 - [ ] **Amazon API Gateway:** Exposición unificada y segura de los endpoints de las funciones Lambda.
- [ ] **CI/CD automatizado:** Pipeline de despliegue continuo (evaluando **GitHub Actions + AWS** o servicios nativos de AWS como **CodeBuild / CodePipeline**).
 ## Estructura general
 - `frontend/` — Interfaz web de la gaceta.
- `lambdas/` — Funciones serverless empaquetadas por operación.
- `buildspec-frontend.yml` / `buildspec-lambdas.yml` — Especificaciones de construcción y despliegue para AWS CodeBuild.
 ## Estado
 Proyecto académico en desarrollo orientado al aprendizaje de arquitectura cloud en AWS.
