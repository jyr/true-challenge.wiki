## Diagrama.

![Parte 1](https://assets-th.s3.us-east-2.amazonaws.com/diagrama.png)


## Componentes.

1. **Diagrama**
2. **VPC**

Se utilizo un VPC exclusivo para agrupar el ambiente de staging.

3. **Internet Gateway**

Da acceso a internet por default a las instancias que se llegarán a generar.

4. **NAT Gateway**

Dado que la Lambda no tiene salida a internet, se generó este componente para ser usado en un ruta más un internet gateway para poder tener acceso a los componentes que se encuentran en el VPC.

5. **API Gateway**

Se uso para facilitar la administración, implementación, mantenimiento del API y como proxy para comunicar al desarrollador con la Lambda que contiene /api/v1/listings.

6. **IAM role** 

Se creó el rol realstate-staging-ZappaLambdaExecutionRole via zappa el cual contiene todos los permisos para accesar a los componentes del VPC (RDS, S3, EC2).

6. **Security Group**

Se usa para cerrar el acceso a la base de datos como a la Lambda.

7. **Lambda**

Contiene el código del API y todas las dependencias que requiere tener instaladas.

8. **RDS**

Se usa Postgresql como servidor de base de datos, contiene una sola.

9. **S3**

Contiene el bucket *zappa-dwjphz146* para almacenar la libreria de geodjango usado para almacenar la latitud y longitud. También se usa para almacenar la última versión del API cuando se hace el deployment.

## Particularidades.

**Puntos de mejora**

* Mejorar la implementación en la parte de upload de imágenes para organizar los directorios usando los ids de los dueños/propiedades de las imágenes.
* Hacer la infraestructura como código, usar algo como Terraform para tener soporte de multiproveedor.
* El uso de zappa + docker ayuda bastante para ofrecer una mejor experiencia al desarrollador y que el mismo puedo hacer sus deployments.
* Implementar una capa de auth (cognito) para proteger el API

**Problemas de la infraestructura** 
* Zappa tiene áreas de oportunidad en la parte de visibilidad de logs. 
