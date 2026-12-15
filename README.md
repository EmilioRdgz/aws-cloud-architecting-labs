# Laboratorios de arquitectura en AWS

En este repositorio documento algunos de los laboratorios guiados y de reto que trabajé en el curso **AWS Academy Cloud Architecting**. Cubren red, seguridad, cómputo, bases de datos, alta disponibilidad, automatización, serverless y contenedores.

Los laboratorios se realizaron en entornos temporales de AWS Academy, con escenarios y código de aplicación proporcionados por el curso. A continuación describo lo que configuré y aprendí.

### Pilares de AWS Well-Architected

El curso se enfoca en los seis pilares del marco **AWS Well-Architected**, y cada laboratorio los tuvo como guía de diseño:

- **Excelencia operativa:** automatizar y mejorar los procesos (CloudFormation, CodePipeline).
- **Seguridad:** proteger los datos y limitar el acceso (IAM, Cognito, security groups, network ACL, KMS).
- **Fiabilidad:** recuperarse de fallas (auto escalado, balanceador, Route 53 con failover, AMI).
- **Eficiencia del rendimiento:** usar bien los recursos y escalar con la demanda.
- **Optimización de costos:** pagar solo lo que se necesita/usa y ajustar los recursos a las necesidades del negocio, sin gastar de más (auto escalado, *serverless*).
- **Sostenibilidad:** reducir el uso de recursos innecesarios y el impacto ambiental.

## Caso principal: la cafetería

Un negocio ficticio de una cafetería que comienza a usar AWS para su página web (promover sus productos), cuyos requisitos van creciendo de un reto a otro.

```mermaid
flowchart LR
    A[Sitio web en S3] --> B[Aplicación en EC2]
    B --> C[Base de datos en RDS]
    C --> D[Red VPC pública y privada]
    D --> E[Balanceo y escalado]
    E --> F[Infraestructura como código]
    F --> G[Reportes serverless]
```

| Fase | Requisito | Qué se hizo | Servicios |
|---|---|---|---|
| 1. Sitio web | Publicar el sitio | Alojamiento de sitio estático | S3 |
| 2. Datos | Pasar a una base administrada | Migración de MariaDB en EC2 a RDS con `mysqldump`, actualización de credenciales y endpoint | RDS, Secrets Manager, Systems Manager, IAM|
| 3. Red | Separar lo público de lo privado | Subredes, bastion host, NAT gateway, security groups y network ACL | VPC, EC2 |
| 4. Disponibilidad | Soportar fallas y picos | Balanceador y grupo de auto scaling en varias zonas | AMI, ALB, EC2 Auto Scaling, CloudWatch |
| 5. Automatización | Desplegar de forma repetible | Plantillas de red y aplicación desplegadas por un pipeline | CloudFormation, CodeCommit, CodePipeline |
| 6. Serverless | Enviar un reporte diario de ventas | Funciones programadas que consultan la base y envían el reporte por correo | Lambda, EventBridge, SNS, RDS |

---
### Diagrama de Red implementado en los Laboratorios 

![Red VPC ](/diagramas/vpc-cafeteria.png)
**Diagrama elaborado en draw.io, basado en el del laboratorio de AWS Academy.**

### Componentes
- **VPC (10.0.0.0/16):** red aislada que contiene todo el entorno.
- **Internet gateway:** conecta la VPC al internet.
- **Subred pública (10.0.0.0/24):** su tabla de rutas envía el tráfico externo al Internet gateway.
- **Bastion host:** punto de entrada mediante SSH, permitido solo desde mi IP.
- **NAT gateway:** da salida a internet a la subred privada, sin aceptar conexiones iniciadas desde fuera.
- **Instancia de prueba:** sirve para comprobar la comunicación con la instancia privada.
- **Subred privada (10.0.1.0/24):** sin acceso directo desde internet.
- **Instancia EC2 privada:** acepta SSH desde el security group del bastion.
- **Security groups:** filtran el tráfico de cada instancia y son *stateful*.
- **Network ACL:** filtran el tráfico de cada subred y son *stateless*.


### Cómo entender el diagrama

El objetivo de este laboratorio fue crear una VPC donde pudiera trabajar con una instancia que no está expuesta a internet.

- La VPC está dividida en dos subredes. La **pública** se comunica con internet a través del Internet gateway y ahí viven el bastion host, la instancia de prueba y el NAT gateway. La **privada** tiene la instancia que quiero proteger.

- Como no puedo entrar directamente a la instancia privada, primero me conecto desde mi computadora al **bastion host** y desde él hacia la instancia privada. El bastion funciona como la puerta de entrada controlada: la instancia privada solo acepta conexiones SSH que vengan de él.

- La instancia privada a veces necesita salir a internet, por ejemplo para actualizarse. Para eso está el **NAT gateway**: su tabla de rutas manda ese tráfico hacia él y así puede salir sin que nadie desde internet pueda iniciar una conexión hacia ella.

- Para la seguridad me imagino un edificio. La VPC es el edificio y cada subred es un piso. La **network ACL** es el guardia en la entrada del piso y el **security group** es la cerradura de cada oficina (instancia en este caso).

- **Network ACL** (guardia) no tiene memoria (**stateless**): revisa lo que sale y también lo que regresa, así que necesita reglas en ambos sentidos. **Security group** (cerradura) sí recuerda (**stateful**): si permite una conexión, deja pasar la respuesta sin otra regla.

- Lo comprobé haciendo ping desde la instancia privada a la de prueba. Funcionaba, hasta que agregué en la ACL personalizada una regla que bloquea el ICMP proveniente de esa instancia.

---
### Diagrama de Arquitectura Serverless implementado en los Laboratorios

![Arquitectura Serverless ](/diagramas/serverless-cafeteria.png)
**Diagrama elaborado en draw.io, basado en el del laboratorio de AWS Academy.**

### Componentes
- **VPC (10.0.0.0/16):** VPC donde vive la aplicación y la base de datos.
- **Zona de disponibilidad A y B:** zona/ubicaciones separadas dentro de la región.
- **Subred pública 1 (10.0.0.0/24):** contiene el servidor de la Cafetería.
- **Servidor de la aplicación (EC2):** ejecuta el sitio donde se registran los pedidos.
- **Subredes privadas 1 y 2 (10.0.1.0/24 y 10.0.2.0/24):** desde aquí la función extractora entra a la red.
- **Interfaces de red de Lambda (ENI):** permiten que la función se comunique con recursos dentro de la VPC.
- **Subredes privadas 3 y 4 (10.0.3.0/24 y 10.0.4.0/24):** reservadas para la base de datos.
- **DB subnet group:** indica a RDS en qué subredes puede ubicar la base.
- **Base de datos principal (RDS):** guarda los pedidos de la cafetería.
- **EventBridge:** inicia el reporte a una hora programada cada día.
- **salesAnalysisReport (Lambda):** pide los datos, arma el reporte y lo publica.
- **salesAnalysisReportDataExtractor (Lambda):** consulta las ventas en la base de datos.
- **Tema de SNS:** recibe el reporte y lo distribuye a los suscriptores.
- **Notificación por correo:** el reporte que llega a quienes confirmaron su suscripción (notificación por correo electrónico).

### Cómo entender el diagrama

El objetivo de este laboratorio era construir un reporte de ventas automatizado con funciones Lambda sin servidor (*serverless*): reporte de ventas que se genera solo todos los días y es enviado por correo.

- La aplicación de la cafetería corre en un servidor en la subred pública de la zona A, que es la que tiene comunicación con internet. Los pedidos que se registran ahí se guardan en la base de datos, que está protegida en la subred privada 4, en la zona B. Las subredes privadas 3 y 4 forman el grupo de subredes de la base de datos.

- Todos los días, EventBridge ejecuta la función Lambda del reporte. Esta le pide la información a la función extractora, que consulta la base de datos. Para llegar a ella usa interfaces de red (ENI) en las subredes privadas 1 y 2, una en cada zona.

- Con los datos de vuelta, la función arma el reporte y lo publica en SNS, que envía la notificación a todos los suscriptores (correo electrónico). En resumen, cada día llega un reporte al correo de quien esté suscrito con Reporte de Análisis de Ventas de la Cafetería. Para probarlo suscribí mi correo y el reporte me llegó.

## Otros patrones practicados

| Tema | Qué se construyó o exploró |
|---|---|
| Identidad y permisos | Usuarios, grupos y políticas con mínimo privilegio (IAM) |
| Conectividad entre redes | VPC peering y VPC Flow Logs hacia CloudWatch |
| Cifrado | Cifrado en S3 y creación de una llave en KMS |
| Autenticación | Aplicación web con Cognito, S3, CloudFront y DynamoDB |
| Escalado | Políticas de target tracking y step scaling, con pruebas de carga |
| Recuperación ante fallas | AMI: copia de una instancia EC2 ya configurada, usada para crear réplicas idénticas al escalar o reemplazar un servidor que falla |
| DNS | Enrutamiento simple, failover y geolocalización en Route 53 |
| Desacoplamiento | Procesamiento de imágenes con S3, SNS y SQS |
| Eventos | Inventario con S3, Lambda, DynamoDB Streams y SNS |
| Contenedores | De monolito Node.js a microservicios en ECS, ECR y ALB con rutas por URL |
| Almacenamiento híbrido | S3 File Gateway (NFS) y replicación entre regiones |

## Evidencias

Apuntes con el paso a paso y capturas de la consola de AWS en la **[migración de una base de datos a Amazon RDS](lab-migracion-rds/migracion-rds.md)**.

- [Insignia AWS Academy Graduate - Cloud Architecting](https://www.credly.com/badges/59b490fe-8b3c-466c-9ae2-88a7ed94cee5/public_url)

---
## Nota sobre los datos de los laboratorios

Todos los laboratorios se hicieron en entornos temporales de AWS Academy. Las cuentas, instancias, direcciones IP, endpoints, ids y credenciales que aparecen en las capturas se crearon solo para esa sesión y dejaron de existir o de funcionar cuando terminó el laboratorio.