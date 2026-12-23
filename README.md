Todos los recursos necesarios para el curso 'Databricks Certified Data Engineer Associate - Guia Completa'

Enlace a Udemy: https://www.udemy.com/course/databricks-certified-data-engineer-associate-guia-completa/

![imagen_portada](https://github.com/user-attachments/assets/b07d7f8c-2e67-4cf2-8ed9-36b7217300c8)


## Nomenclatura actual de Databricks

Los recursos de este repositorio se han actualizado para utilizar **Databricks Data + AI Platform**, **Lakeflow Spark Declarative Pipelines** (API `pyspark.pipelines`), **Lakeflow Jobs**, **Declarative Automation Bundles** y **Git folders**. Los vídeos anteriores pueden mostrar nombres históricos.

- [Práctica guiada Lakeflow Spark Declarative Pipelines](notebooks/Module_3_01_LSDP_Pipeline_Ecomotive.ipynb).
- Auto Loader: opciones de lectura actuales y detección administrada de file events cuando la ubicación externa lo permite.
- Las prácticas de `GLOBAL TEMP VIEW` y Z-ORDER se conservan como ejemplos de compatibilidad; para nuevos diseños considera vistas de Unity Catalog y liquid clustering.
- Monitorización: Spark UI en compute clásico; Query Profile en serverless; system tables para observabilidad gobernada.
- El archivo [databricks.yml](notebooks/databricks.yml) es un ejemplo de Declarative Automation Bundles. Adapta el workspace y la ruta de despliegue a tu entorno; las rutas de notebooks son relativas a ese archivo. No despliegues en un workspace ajeno ni actives el horario automáticamente.

[Glosario de cambios de nombre](https://docs.databricks.com/aws/en/resources/product-name-changes). Ejecuta los ejemplos que resetean o modifican tablas únicamente en un entorno de laboratorio dedicado.
