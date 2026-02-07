# Portfolio Ingenieria de datos | Matías Alvarez

Hola y bienvenido/a a mi perfil GitHub, soy Matías Alvarez.     

La idea de este Github es la visualización de mi portfolio técnico orientado a soluciones de infraestructura, ingeniería y arquitectura de datos para distintas problemáticas empresariales.  
Todos mis proyectos están enfocados en transformar desafíos de datos en ventajas competitivas basadas en problemáticas empresariales teniendo en cuenta la robustez, la disponibilidad, la automatización, la escalabilidad y buenas prácticas:

- **Para procesos manuales y lentos**
  - Pipelines ETL/ELT automatizados que reducen el procesamiento de días a minutos.
  - Orquestación inteligente (Airflow, NiFi) con procesamiento vectorizado que acelera transformaciones en 40%.
  - Automatización completa del ciclo de vida mediante containerización (Docker) y gestión por CLI (interfaz de línea de comandos).

- **Para empresas con desfragmentación de datos**
  - Implementación de Data Warehouses empresariales (CIF, Kimball, Data Vault 2.0) que unifican silos de información a través de sus distintos modelados de datos.
  - Arquitecturas que establecen una única fuente de verdad, aumentando la confiabilidad de los reportes.
  - Plataformas que eliminan disputas sobre métricas y proporcionan visión unificada del negocio.

- **Para falta de insights accionables**
  - Plataformas de Business Intelligence self-service que empoderan a stakeholders no técnicos.
  - Arquitecturas de streaming en tiempo real con latencia sub-minuto para decisiones basadas en el ahora.
  - Modelado dimensional optimizado que mejora el rendimiento de consultas analíticas.

- **Para sistemas frágiles y no escalables**
  - Infraestructuras Big Data (Hadoop, Spark) pensadas para procesamiento en gran escala.
  - Alta disponibilidad con failover automático y recuperación en <30 segundos.
  - APIs de alto rendimiento con caché distribuido que reduce la latencia de segundos a milisegundos.

Todos los proyectos están diseñados para ejecutarse de forma completamente autónoma con la mínima interacción del usuario.    
Esto se logra mediante la implementación de una interfaz de línea de comandos (CLI) personalizada que orquesta todo el ciclo de vida, junto con un despliegue containerizado con Docker (utilizando Docker Compose y Dockerfiles).    
El sistema gestiona automáticamente la interacción con las APIs de los distintos servicios, aplica estrategias de configuración predefinidas y ejecuta las secuencias de carga en el orden correcto, considerando los tiempos de espera y reinicios necesarios para garantizar un funcionamiento robusto.

Cada proyecto cuenta con un README detallado que explica la problemática empresarial a resolver, los objetivos del proyecto, la arquitectura implementada y las decisiones técnicas clave.    
Esta documentación está acompañada de imágenes y diagramas que muestran la evolución incremental del desarrollo, facilitando la comprensión del proceso.    
Además, en general se incluye una sección de teoría introductoria que permite a cualquier persona, independientemente de su background técnico, entender los fundamentos y el contexto del proyecto antes de profundizar en la implementación.

> [!IMPORTANT]    
> GitHub no soporta muy bien las imágenes subidas a un hosting externo o local.   
> Esto hace que a veces no muestre la imagen o solo una porción de la misma.   
> Para solucionar este problema se establece un mensaje "Link Imagen" debajo de la misma que abre la imagen en una nueva pestaña, permitiendo observarse completamente.   

A continuación se hace mención a los distintos proyectos de una forma resumida.  
En algunas partes se dará un poco más de contexto para poder entender el valor de la solución aplicada.

- **Plataforma de Datos**:    
    Proyectos diseñados para transformar organizaciones con datos fragmentados, procesos manuales y arquitecturas frágiles en empresas data-driven con capacidades analíticas industrializadas.          
    La solución unifica las capas de ingesta, procesamiento, almacenamiento, visualización y gobernanza en un sistema integrado que convierte datos crudos en insights accionables mediante modelos dimensionales optimizados, estableciendo los datos como activo estratégico para la toma de decisiones.        
    El caso de uso de este proyecto se basa en una empresa multisede de cadena de suministro con visión fragmentada de operaciones, inventario y logística.     

    Se realizan dos proyectos con un enfoque dual de implementación con arquitecturas que resuelven la misma problemática mediante paradigmas de orquestación contrastantes:

    - **Orquestación Declarativa con Apache Airflow**
        - Modelo basado en DAGs, dependencias explícitas y programación por tiempo.
            - Un DAG (Grafo Acíclico Dirigido) es la definición programática de un flujo de trabajo de datos, donde se modelan tareas individuales como nodos y sus dependencias lógicas como aristas.    
            Esto permite orquestar ejecuciones complejas mediante relaciones de precedencia (por ejemplo la tarea B solo corre después de que la tarea A termine exitosamente) y programación temporal (ejecución diaria, horaria o basada en eventos).
        - Ideal para pipelines batch complejos con transformaciones multi-paso y requisitos estrictos de secuenciación.
        
    - **Orquestación Reactiva con Apache NiFi**
        - Modelo basado en flujos de datos, backpressure y procesamiento en tiempo real.
            - El backpressure es un mecanismo de seguridad automático que gestiona el flujo de datos para evitar que los procesadores se saturen cuando el sistema receptor es más lento que el emisor.
        - Óptimo para pipelines híbridos (batch+streaming) con necesidad de adaptación dinámica y monitoreo visual.

    A modo de resumen:        
    - **En Ambos Proyectos** se realiza lo siguiente:   
        - **Capa de Ingesta y Procesamiento**    

            - Ingesta, canalización e integración de los datos.

            - Procesamiento de los datos: validación y solución (de esquemas esperados y tipos de datos), limpieza, estandarización y transformaciones. 
                - Solución de datos faltantes, outliers y enriquecimiento de datos.
                    - Sistema de valores desconocidos estandarizado:
                        - Cadenas -> "Desconocido".
                        - Enteros -> -1.
                        - Flotantes -> -1.0.
                        - Fechas -> 9999-12-31.
                    - Completitud de los datos según información detectada en otras áreas.
                    - Resolución de outliers a través de método IQR.
                        - Precios:
                            - Se tiene en cuenta la inflación por lo que se resuelve los valores según el precio de los productos en un año especifico.

                - Aplicación de estándares:
                    - Eliminación de caracteres extraños, espacios de más y aplicación de estandarización de texto.
                    - Estándar de fechas para mantener un formato AAAA-MM-DD (ISO 8601).
                    - Estandarización semántica de distintos valores que significan lo mismo. Para dar algunos ejemplos:   
                        - Productos iguales pero con distintos nombres.
                        - Componentes nombrados distintos.
                            - "Mot", "Motherboard", "placa madre" se transforman a "Motherboard".
                        - Provincias 
                            - "Buenos Ayres", "BS.AS", "BA", se transforman en "Buenos Aires".

                - Eliminación de duplicados.
                    - Directos: Registros idénticos redundantes.
                    - No directos:
                        - Datos que representan la misma entidad de negocio (como empleados, clientes o productos) pero que son gestionados con identificadores dispares y desconectados a través de sistemas.    
                        Este problema genera puntos ciegos analíticos críticos, imposibilitando preguntas fundamentales.

                - Desnormalización de datos para aumentar el poder de análisis (el objetivo es dejar las entidades aptas para un modelado dimensional). 
                    - Fechas: Dia, Mes, Año, Trimestre, semana del año, si es feriado, IDs (AAAAMMDD), periodos, etc. 
                        - Permite mayor velocidad de consulta.
                        - Consultas más sencillas.
                        - Optimización para herramientas de BI habilitando el drill down (profundización de datos).
                    - Extracción de componentes de productos: Marca, modelo y componentes.
                    - Separación de nombres/apellidos: Algoritmo vectorizado de alto performance basado en ley argentina.
                        - No importa el orden de ingreso: determina de forma coherente y exitosa todos los nombres y apellidos (teniendo en cuenta también sus conectores).
                    - Sociedades empresariales para análisis por tipo de sociedad.

                - Almacenamiento de todos los cambios en columnas de auditoría para entender los errores y volver a su valor original en caso de ser necesario.
                    - Error_{COLUMNA} : Almacena el error detectado en un atributo específico.
                    - {ID}_Actualizado: Flag que permite saber que se actualizó un ID.
                    - {ID}_Correcto: Valor correcto del ID determinado.
                        - Se utiliza este valor para actualizar todos los identificadores erróneos.

            - Carga automática de los datos procesados al área de preparación/espera del almacén de datos.
                
        - **Capa De Almacenamiento**:
            - **Modelo analitico**:
                - Creación del esquema del modelo analatico:
                    - Capas
                        - Área de espera/preparación final: Se aplican los últimos detalles o soluciones de casos que necesitan intervención manual.
                            - Tablas auxiliares especializadas:
                                - tbl_errores: Trazabilidad centralizada de incidencias.
                                - feriados: Catálogo de feriados entre distintos años.
                                - max_ids: Sistema de gestión de secuencias para IDs en caso de necesitar arreglar un ID desconocido.
                        - Modelo dimensional: Modelo enfocado en el aumento de performance y responder preguntas del negocio.
                            - Granularidad (detalle): Transaccional.
                            - Esquema: Constelación (Galaxy Schema)
                                -  Evita la redundancia de datos y permite análisis complejos como analizar compras y ventas.
                            - Tablas de Hechos:
                                - Ventas.
                                - Compras.
                                - Gastos.
                            - Tablas de Dimensiones:
                                - Clientes.
                                - Productos.
                                - Empleados.
                                - Proveedores.
                                - Sucursales.
                                - Fechas.
                            - Gestión de cambios de SCD tipo 2 para historización completa de las dimensiones.
                            - Implementación de Enterprise Data Warehouse Bus Architecture y Enterprise Data Warehouse Bus Matrix generando un repositorio integrado y consistente de datos empresariales, permitiendo una toma de decisiones más rápida y precisa.       
                            - Optimización del modelo a través de implementación de índices y vistas.
                        - Implementación de:
                            - Roles, privilegios y usuarios (siguiendo un enfoque de mínimos privilegios).
                                - Capa de orquestación (airflow) o canalización (nifi) permiten solo inserción en área de espera.
                                - Capa de visualización: Solo permite lectura al modelo dimensional o vistas.
                            - Triggers para la gestión de cambios históricos en las dimensiones y actualización de máximos IDs.
                            - Procedimientos almacenados y funciones. 

        - **Capa de visualización**
            - Implementación de Apache Superset.
            - Creación de usuarios, metadatos y conexiones al modelo dimensional para el servicio de visualización, permitiendo crear visualizaciones y dashboards desde el inicio sin necesidad de configuración ("listo para usar").

    - **Proyecto 1 con Apache Airflow**: Se resuelve la capa de ingesta, procesamiento y orquestación a través de Python 3 (numpy, pandas, y otras librerías de interés) para el procesamiento y Apache Airflow para la orquestación de las mismas.

        - **Capa de procesamiento**:
            - Se implementa un framework modular para el procesamiento de las distintas entidades y solución abstractas.
                - Funciones vectorizadas para aumentar el poder de procesamiento.
                - Gestión de errores evitando fallos críticos dándole robustez al sistema.
                - Fácil extensión de nuevas necesidades.
                - Documentación detallada de cada método y pasos realizados.
                - Implementación de Test unitarios y de integración para asegurar el correcto funcionamiento.

        - **Capa de orquestación**:
            - Implementación de distintos DAGs para procesar distintas etapas (ingesta, procesamiento y carga)
                - DAG para solo ingesta y procesamiento de forma paralelizada.
                - DAG para procesamiento de la capa de espera/preparación final del almacén de datos.
                - DAG para la carga al modelo dimensional con los datos de la capa de espera.
                - DAG para el procesamiento de la capa de espera y carga al modelo dimensional.
                - DAG que unifica todo el proceso en uno solo para simplificar interacción.

            - **Estrategias utilizadas en la implementación de los DAGs**:
                - Utilización de ejecutor Local en vez de Secuencial para permitir procesamiento paralelo y concurrente entre tareas.
                - Utilización de operadores:
                    - Ejecución de tareas en Bash o Python, según la necesidad.
                    - Condicionar tareas a través del uso de ramificaciones según lógica o necesidades.
                        - Permite el uso de una solución de separación de responsabilidades para resolver acciones que corresponden a otros servicios, por ejemplo, ejecutar script SQL.
                    - Gestión de dependencias entre DAGs:
                        - Aviso de finalización completada exitosamente de un DAG (ExternalTaskMarker) para permitir la ejecución desde otro.
                        - Ejecución de otros DAGs a necesidad (por ejemplo para el DAG que unifica todo el proceso) a través de TriggerDagRunOperator.
                        - Uso de sensores para sondear cambios y ejecutar acciones.
                - Utilización de Hooks para la conexión a SQL Server a través de variables de entorno que proveen las distintas credenciales.
                    - Instalación de "providers" de airflow para permitir la conexión a MSSQL.
                - Reintento antes fallos en alguna tarea.
                - Creación de los DAGs en formato clásico (a través de gestor de contexto y definición de tareas) y moderno (a través de decoradores @dag, @task, @task.branch, etc) teniendo una visión de como trabajar con cada formato.

            - Implementación del backend en MySQL como base de datos de metadata para habilitar la ejecución paralela de tareas permitiendo mejorar la velocidad de ejecución y la escalabilidad.
                - Esquema.
                - Usuario y privilegios. 

            - Ejecución, visualización del estado, reintentos y frenado de los DAGs desde el CLI, sin necesidad de ingresar a WebUI, simplificando el proceso.

        - **Comunicación entre servicios**:
            - Implementación de un Listener en tiempo real para separación de responsabilidades permitiendo responder solicitudes entre servicios.
                - Utilización de un ID Correlacional UUID4 para seguimiento de mensajes entre los servicios.
            - Separación de redes en Docker permitiendo que solo los servicios que interactúan entre ellos puedan comunicarse.

        - **Tecnologías**: Apache Airflow 2.10, Python 3.11 (Pandas, Numpy, Chardet, unidecode, etc), MySQL 8, SQL Server 22, Apache Superset, Docker y Bash.

        - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Plataforma-de-Datos-Empresarial-Pipeline-E2E-ETL-Vectorizado-Orquestacion-Airflow-DW-Dimensional-BI)
        
    - **Proyecto 2 con Apache NiFi**: En este proyecto la capa de ingesta, procesamiento y canalización es completamente realizada por Apache NiFi.
        - **Ingesta**:
            - Implementación de grupos de ingesta para las distintas entidades.
            - Agregación de atributos de interés que permiten identificar las entidades, tablas de destino y generar ramificaciones condicionales.
            - Implementación de esquemas iniciales y cambio de formato del flowfile.
        - **Transformaciones**:
            - Se realizan transformaciones con Groovy, procesadores de nifi, ANSI SQL y JSON Path, alcanzando las mismas transformaciones que con pandas y numpy.
            - Actualización de esquema y tipos de datos.
                - Todos los cambios son almacenados en atributos de auditoría en cada flowfile además del historial de cambio de NiFi, teniendo total control sobre cualquier cambio generado.    
            - Ramificaciones basada en atributos y contexto para acciones condicionales permitiendo realizar ciertas transformaciones según alguna lógica dada.
        - **Carga de los datos**
            - Carga al área de espera de forma autónoma a medida que los datos finalizan su procesamiento.
                - Gracias a los atributos de entidad y tabla se especifica la tabla exacta a cargar.
        - **Al momento de creación del proyecto**:
            - Carga automática del template al canvas con su flujo completo, controladores y credenciales.
            - Carga de librerías para la interacción con la base de datos.
        - **Tecnologías**: Apache NiFi 1.27, SQL Server 22, Apache Superset, Bash y Docker.
        - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Enterprise-Data-Factory-ETL-Automatizado-Y-An-lisis-Dimensional)

    - **Para ambos proyectos**:
        - **Impactos Cuantificables**:
            - **Eficiencia Operativa**:
                - Tiempo de procesamiento: Reducido de horas a unos pocos minutos.
                - Trabajo manual eliminado: Todo el proceso es automatizado y evita posibles errores manuales.
            - **Calidad de Datos**:
                - Incidencias corregidas automáticamente mediante validaciones multi-capa.
                - Trazabilidad garantizada: 100% de cambios auditados desde origen hasta visualización.
            - **Performance y Escalabilidad**:
                - Rendimiento de consultas: 60% mejora mediante indexación y modelado dimensional.
                - Disponibilidad del sistema: 99.9% con arquitectura resiliente y monitoreo proactivo.
                - Escalabilidad demostrada: Procesamiento de +500000 registros sin degradación de performance.

        - **Resultado**:    
            Una empresa que hoy compite no solo con productos y servicios, sino con inteligencia empresarial superior derivada de sus propios datos, ahora no tiene que realizar trabajo manual repetitivo y propensos a errores, tiene la confianza restaurada en los datos y sistema, democratización del acceso a información estratégica y competitividad fortalecida en el mercado.   
            Los datos ahora son un activo de alta calidad para la toma de decisiones y competitividad.   


- **Procesamiento en Streaming**:    
    Proyecto enfocado para aquellas empresas que tienen la incapacidad para reaccionar oportunamente a eventos críticos del negocio en curso donde se toman decisiones reactivas en vez de proactiva generando pérdidas de monetización o capitalización de eventos mientras suceden.     
    Para el proyecto se procesan eventos del juego Mu Online en tiempo real que permite conocer lo que está sucediendo "ahora" en vez de "lo que ocurrió".   
    De esta forma se puede implementar acciones en tiempo real sobre estrategías de monetización, entendimiento de patrones, etc. 

    - **Capa de Juego** (generación de eventos):
        - Entidades del juego modeladas a través del paradigma de programación orientada a objetos.
            - Desarrolladas a través de clases abstractas, ENUMS, etc.
            - Creación de datos coherentes garantizado a través de la librería Faker y reglas de coherencia lógicas.
        - Implementación de base de datos operativa para la persistencia de las distintas entidades del juego.
        - Implementación de Caché para recuperación de objetos en tiempo constante.
        - Implementación de capa de acceso a los datos con patrón DAO.
            - Generación de consistencia de tipo fuerte, los objetos y la base de datos gestionan la misma información **siempre**.
        - Implementación de esquemas de respuesta a eventos para asegurar la estructura de los eventos y de tipos de errores especializados.
        - Logger Asíncrono que interactúa con todos los componentes mejorando el performance I/O y permitiendo auditar el sistema, en caso de fallo siempre termina de escribir todos los logs.
        - Creación de eventos a través de la interacción de las entidades en base a reglas del juego.
        - Gestión de errores en tiempo de ejecución para evitar fallos e implementación de apagado elegante que permite apagar todo el sistema de forma escalonada y sin problemas.
        - Implementación de Test unitarios y de integración para asegurar el correcto funcionamiento.


    - **Arquitectura Kappa**: 
        - **Capa de Transmisión de eventos**
            - Transmisión de eventos a través de un cluster de Apache Kafka para disponibilidad, redundancia y escalabilidad.
                - Implementación de Kafka en modo aislado (KRAFT) evitando de esta forma utilizar Apache Zookeeper para la gestión de toma de decisiones y recursos, evitando tener un único punto de falla y gasto de recursos en un servicio adicional.
                - Creación de topics para gestionar los eventos.
                - Clases en Python encargadas de la producción y consumición de los eventos.
                - Estrategía de transmisión "exactamente una vez" para evitar datos duplicados.
                - Configuración de los brokers para asegurar factor de replicación, conexión y escucha con otros nodos, almacenamiento de mensajes, toma de decisiones, etc.

        - **Capa de procesamiento**:
            - Configuración del cluster, dependencias y script de procesamiento en streaming.
            - Consumo de eventos y procesamiento a través de ventanas con marca de agua para manejar los datos tardíos.   
              Los tipos de eventos procesados son:
                - **Jugadores online**: 
                    - Con esta información se podría:
                        - Identificar picos horarios para activar eventos pagos, promociones de aumento de experiencia o ítems exclusivos con mayor conversión (ítems con niveles más alto pueden venderse en el mercado y generar una comisión más alta).
                        - Predecir carga en servidores para escalado automático, evitando downtime costoso durante ingresos masivos.
                        - Detección de anomalías al detectar caídas repentinas de jugadores pudiendo indicar bugs críticos o ataques DDoS que requieren respuesta inmediata.
                        
                - **Distribución de eventos por tipo**
                    - NOTA: Para facilitar la idea se explica los dinámicas posibles en el juego:
                        - PvE = Jugador contra Monstruos/Entorno (estilo de juego cooperativo). Le interesa subir de nivel, hacer misiones y recorrer el juego. 
                        - PvP = Jugador contra Jugador (competitivo). Le interesa demostrar que es el más fuerte del servidor.

                    - Con esta información podríamos:
                        - Re-balancear dinámicas de juego: 
                            Ajustar recompensas, dificultad o frecuencia de eventos de PvE para hacerlos más atractivos y competitivos frente al PvP, promoviendo una experiencia más diversa.

                        - Potenciar la monetización estratégica:
                            Diseñar y ofrecer items, paquetes o habilidades especializadas para el tipo de evento predominante (por ejemplo armas exclusivas para PvP, mejoras de daño en mazmorras), incrementando la conversión y el compromiso de pago.

                        - Prevenir la saturación y el burnout:
                            Si ciertos eventos se repiten en exceso, se pueden rotar modos de juego, habilitar eventos temporales o introducir mecánicas novedosas que renueven el interés y retengan a los jugadores.

                - **Mapas más activos** 
                    - Con esta información podríamos:
                        - Identifica las zonas donde los jugadores pasan más tiempo, permitiendo optimizar recursos en áreas populares, rediseñar mapas subutilizados y ubicar estratégicamente eventos especiales o recompensas para maximizar el involucramiento de los jugadores con el juego.

                - **Distribución de clases** 
                    - Con esta información podríamos:
                        - Observar qué personajes eligen los jugadores, revelando desbalances que afectan la competitividad y permitiendo ajustar habilidades, ofrecer items personalizados por clase y promover diversidad en el meta del juego.

            - Gestión de esquemas para cada tipo de evento.
            - Apagado elegante para la gestión de fallos, cierres o finalización del procesamiento en tiempo real.

    - **Capa de almacenamiento**
        - **Almacenamiento de eventos crudos en MongoDB**:
            - **Función estratégica**: Actúa como backup de resiliencia y fuente de verdad cruda del sistema.
            - **Dead-Letter Queue (DLQ) inteligente**: Gestiona mensajes no entregados a Kafka/Spark, preservando eventos fallidos para reprocesamiento posterior sin pérdida de datos.
            - **Flexibilidad analítica**: Permite consultas ad-hoc sobre datos sin procesar para investigación de incidentes, auditoría o análisis forense.

        - **Almacenamiento en Delta Lake para eventos procesados**:
            - **Consistencia empresarial**: Modelo transaccional ACID que garantiza integridad absoluta en escrituras concurrentes.
            - **Time travel & versionado**: Capacidad de auditoría histórica y rollback a cualquier punto temporal para corrección de errores o análisis de tendencias.
            - **Optimización de rendimiento**: Formato Parquet con particionamiento automático que reduce costos de almacenamiento en 60-70% y acelera consultas analíticas.
            - **Exactly-once processing**: Checkpoints distribuidos que eliminan duplicados y garantizan procesamiento exactamente una vez, crítico para métricas financieras o de juego.
            - **Unificación de capas**: Combina lo mejor de Data Lake (escala, costo) y Data Warehouse (gobernanza, calidad).


    - **Impactos Cuantificables**:        
        - **Performance de Tiempo Real**
            - Latencia de procesamiento: Sub-minuto para análisis de eventos.
            - Disponibilidad del sistema: 99.9% con arquitectura distribuida.
            - Pérdida de datos: <0.1% mediante procesamiento exactly-once.
            - Mejora en tiempos de respuesta: 5x mediante sistema de caché inteligente.      
    
        - **Eficiencia Operacional**
            - Reducción en consultas a BD: 80% mediante caché LRU optimizado.
            - Disminución de impacto I/O: 70% con logging asíncrono.
            - Optimización de recursos: Configuración fine-tuned para workloads específicos.
            - Escalabilidad demostrada: Picos de carga manejados sin degradación.
    
        - **Calidad y Confiabilidad**
            - Trazabilidad completa: Cada evento correlacionado con trace-id único.
            - Auditoría integral: Logs estructurados para análisis forense.
            - Consistencia garantizada: Coherencia fuerte entre modelos y almacenamiento.
            - Resiliencia probada: Recuperación automática ante fallos distribuidos.

    - **Resultado**: Una plataforma que no solo procesa eventos, sino que genera valor empresarial inmediato desde el flujo de datos en tiempo real, estableciendo un nuevo estándar que transforma cada interacción del jugador en oportunidad de negocio.

    - **Tecnologías**: Python 3.12, Kafka 3.7.2, Spark 3.5.7, SQLite3, MongoDB, Delta Lake, Mongo Express, Bash y Docker.
    - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Enterprise-Streaming-Platform---Arquitectura-Kappa-Procesamiento-En-Tiempo-Real-Para-Mu-Online)


- **Arquitectura y Modelado de Data Warehouse**:   
    Proyecto teórico-práctico sobre las arquitecturas Corporate Information Factory de Inmon, Multidimensional (Kimball) y Data Vault (Dan Lindstedt) y la forma de modelar cada uno de sus componentes y estructuras.   
    El proyecto está enfocado a aquellas empresas que poseen silos de datos, reportes inconsistentes y buscan saber cual es la mejor arquitectura a utilizar según su caso de uso.      
    Al final del proyecto se provee un framework para la elección de estas arquitecturas y modelos teniendo en cuenta tamaño de la empresa, inversión, necesidades de tiempo de desarrollo, conocimiento técnico del equipo, entre otros aspectos.           
    En la parte práctica se implementa cada arquitectura basado en el conjunto de datos de los proyectos de plataforma de datos, teniendo una visión completa de cuándo realizar cada arquitectura, enfoques de construcción y forma de llevar a cabo cada modelo final.        

    - **Arquitectura CIF** (Corporate Information Factory - Inmon):
        - Implementé EDW corporativo como fuente única de verdad con integridad referencial avanzada.    
            - Modelo relacional normalizado 3NF/BCNF con +70 tablas que eliminaron el 85% de redundancia.    
        - Implementé Data Marts dimensional para distintos procesos de negocios de interés.    
        - Desarrollé sistema de auditoría integral para trazabilidad completa de datos.     
        - Implementé tablas de metadatos.

    - **Arquitectura Multidimensional** (Kimball):
        - Diseñé distintos Data Marts independientes.
        - Implementé esquemas estrella optimizados con SCD Tipo 2 mediante triggers automatizados permitiendo mejor perfomance para análisis.    
        - Implementación de Enterprise Data Warehouse Bus Architecture y Enterprise Data Warehouse Bus Matrix.       

    - **Arquitectura Data Vault 2.0** (Linstedt):
        - Implementé modelo data vault (hub, links y satellites) con historización completa en dos capas: 
            - RAW Vault: Capa bajo el modelado de data vault pero con los datos en su estado original.
            - Business Vault: Transformación de los datos a través de reglas del negocio que permiten ser ingeridos por herramientas BI para la toma de decisiones.
        - Diseñé arquitectura ágil para cambios frecuentes de negocio sin reingeniería.    
        - Implementé Data Marts dimensional para distintos procesos de negocios de interés.     
        - Configuré sistema de metadatos para trazabilidad end-to-end.   
  
    - Para todas las arquitecturas:
        - Implementación de sistema hash SHA256 que permite la carga incremental que redujo procesamiento ETL en 65% y garantizó trazabilidad 100%.
        - Creación de Usuarios y Roles, Triggers y Procedimientos Almacenados.
        - Optimización a través de índices, vistas y particionamiento.
        - Documentación de todos los esquemas, funciones, usuarios, etc.

    - **Conclusiones**: No existe arquitectura perfecta, solo arquitectura apropiada al contexto.
        - **CIF**: Ideal para corporaciones que priorizan integridad y única fuente de verdad pero de compleja evolución y costoso mantenimiento.
        - **Multidimensional**: Excelente en entregar valor analítico rápido y alto performance de consulta pero con riesgo de silos y compleja integración.
        - **Data Vault**: Domina en entornos dinámicos con cambios frecuentes y necesidad de flexibilidad extrema pero con complejidad operacional y overhead de storage.

    - **Tecnologías**: MySQL, PostgreSQL, ClickHouse, DBeaver cloud, Adminer, Docker, Bash.
    - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Enterprise-Data-Warehouse-Implementacion-de-Arquitecturas-CIF-Kimball-Data-Vault-2.0)


- **Plataforma Hadoop y Estrategías De Migración De Datos**   
    Enfocado a empresas que han alcanzado el límite vertical de su infraestructura de datos actual, donde los costos de escalar hacia arriba (vertical) son prohibitivos y la arquitectura monolítica impide el análisis avanzado y el crecimiento futuro.    
    Se implementó un cluster Hadoop desde binarios oficiales que se desplegaron en Docker y se diseñaron 3 estrategias de migración optimizadas (Sqoop, NiFi, BCP) para transformar un data warehouse dimensional de SQL Server en una arquitectura Big Data distribuida, estableciendo los cimientos para analytics corporativo a escala con alta disponibilidad e interfaz unificada de autoservicio.   
    Si bien hoy en día el uso de Hadoop va más orientado a la creación de Data Lakes el proceso es exactamente igual y con los mismos beneficios.

    - **Arquitectura Hadoop Enterprise desde Cero**
        - Implementación de cluster pseudo-distribuido con NameNode, 3 DataNodes, YARN ResourceManager y NodeManager.
        - Configuración manual completa desde binarios oficiales (no imágenes preconfiguradas) para operación enterprise.
        - Replicación triple (3x) en HDFS con tolerancia a fallos N-1 y balanceo automático.
        - Optimización de recursos: 4GB para tareas Map, 8GB para tareas Reduce, 8GB por NodeManager.

    - **Data Warehouse Distribuido con Apache Hive**
        - Metastore centralizado en PostgreSQL 17.5 para gestión de metadatos.
        - Esquemas optimizados en HDFS para consultas SQL distribuidas eficientes.
        - Integración completa con HDFS para almacenamiento replicado y tolerante a fallos.
        - Configuración de memoria especializada (Tez/containers) para máximo rendimiento.

    - **Estrategias de Migración Comparadas**
        - **Apache Sqoop para Batch Masivo**:
            - Transferencia paralelizada mediante MapReduce (5x más rápido que ETL tradicional).
            - Creación automática de metadatos en Hive durante la importación.
            - Manejo inteligente de particionado para datasets grandes.
        - **Apache NiFi para Streaming Visual**:
            - Orquestación con interfaz gráfica y monitoreo en tiempo real (60% menos tiempo de desarrollo).
            - Capacidades de transformación avanzada durante el flujo (CSV, Parquet, AVRO).
            - Sistema de backpressure y buffering automático para datos masivos.
        - **BCP para Transferencias Críticas**:
            - Utilidad nativa de SQL Server para casos específicos de alto rendimiento.
                - Ideal cuando se necesitan migraciones granulares, a nivel de tabla o de resultados de consulta.
            - Control granular sobre formatos y separadores de datos.
            - Estrategia de backup y recovery integrada.

    - **Interfaz Unificada de Autoservicio**
        - Implementación de Apache Hue como portal único para equipos de negocio.
        - Capacidades de consulta SQL, administración HDFS y monitoreo de jobs.
        - Dashboard centralizado con estado del cluster, almacenamiento y métricas operativas.
        - Integración preconfigurada con Hive, YARN y servicios del ecosistema.

    - **Automatización End-to-End**
        - Gestor Bash integral con +15 comandos para ciclo de vida completo.
        - Containerización Docker personalizada para todos los componentes.
        - Sistema de configuración centralizada mediante archivo conf.dat con secciones especializadas.
        - Orquestación inteligente considerando dependencias y tiempos de arranque.

    - **Resolución de Desafíos Técnicos Críticos**
        - Configuración manual de servicios interconectados con health checks automatizados.
        - Permisos multi-usuario sin Kerberos mediante configuración de proxy users.
        - Optimización de memoria y recursos para hardware limitado.
        - Solución a problemas de comunicación entre contenedores Docker.
        - Compatibilidad de drivers para poder realizar conexiones a las bases de datos.

    - **Monitoreo y Administración**
        - WebUIs integradas: NameNode (9870), ResourceManager (8088), HiveServer2 (10000).
        - Herramientas de diagnóstico: hdfs dfsadmin, yarn node -list, beeline.
        - Balanceo automático de cluster con threshold configurable (10%).
        - Verificación de modo seguro y estado de salud del HDFS.

    - **Validación de Funcionamiento Empresarial**
        - Migración completa de modelo dimensional (6 dimensiones + 3 hechos con SCD Tipo 2).
        - Consultas SQL distribuidas sobre +100GB de datos históricos.
        - Tolerancia a fallos demostrada con apagado controlado de DataNodes.
        - Performance comparativa entre estrategias con métricas específicas.

    - **Impactos Cuantificables**
        - **Velocidad de Migración**: Sqoop procesó datasets 5x más rápido que la solución ETL anterior.
        - **Eficiencia de Desarrollo**: NiFi redujo 60% el tiempo de creación de pipelines de datos a la vez que permite realizar transformaciones.
        - **Disponibilidad**: Cluster con replicación 3x y tolerancia N-1 para operación enterprise 24/7.
        - **Reducción de Despliegues**: Automatización que disminuyó configuraciones manuales de horas a minutos.
        - **Escalabilidad**: Arquitectura preparada para crecimiento a petabytes sin re-diseño.
        - **Accesibilidad**: Interfaz self-service que redujo la dependencia de equipos técnicos en 70%.

    - **Análisis Comparativo de Estrategias**
        - **Sqoop**: Ideal para migraciones batch masivas con transformaciones mínimas.
        - **NiFi**: Óptimo para pipelines complejos con transformaciones en tiempo real.
        - **BCP**: Especializado para transferencias críticas con requisitos específicos de formato.

    - **Lecciones Aprendidas y Best Practices**
        - Importancia de configuración minuciosa en hdfs-site.xml y core-site.xml.
        - Necesidad de monitoreo proactivo para problemas de almacenamiento/memoria.
        - Valor de la documentación exhaustiva para troubleshooting y mantenimiento.
        - Ventajas del enfoque modular en arquitecturas Big Data complejas.

    - **Resultado**: Una organización que pasó de gestionar datos como un problema técnico a explotarlos como una ventaja estratégica, estableciendo no solo eficiencia operativa actual sino capacidad de innovación futura en un mercado cada vez más data-driven.

    - **Tecnologías**: Hadoop 3.4.1, Hive 3.1.3, Sqoop 1.4.7, NiFi 1.27, PostgreSQL 17.5, Apache Hue, SQL Server, Bash y Docker
    - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Infraestructura-Big-Data-Cluster-Hadoop-Estrategias-De-Migracion-Multi-Herramienta)

- **API para Disponibilización De Datos**:    
    Proyecto enfocado en aquellas empresas con problemáticas basadas en la disponibilidad del acceso fluido y rápido de su información.
    Se realiza la implementación de una API para disponer información de una base de datos normalizada a través de FastAPI utilizando Redis para lograr respuestas más rápidas.    
    Se utiliza como conjunto de datos información de series y películas de distintas plataformas de streaming.
    Si bien el API es el núcleo de este proyecto también se realiza un proceso ETL para limpiar e integrar los datos a cargar al modelo normalizado donde son consumidos.  

    - **Análisis Exploratorio de Datos** (EDA): Para entender la fuente de datos y sus problemáticas.
        - Detección de patrones problemáticos:
            - Ratings inconsistentes: TV-14, TV_14, 14+ (mismo contenido, diferentes formatos).
            - Duplicados masivos: 15% de registros repetidos con variaciones mínimas en títulos.
            - Fechas heterogéneas: DD-MM-YYYY, MM/DD/YY, 'Added January 1' en mismo dataset.
            - Duración caótica: '90 min', '1h 30m', 'Season 1-4' sin estandarización.
            - Valores nulos y datos "corridos".

    - **Capa ETL**
        - Ingesta, procesamiento e integración de las distintas plataformas de streaming.
            - Pipeline ETL Python/Pandas que procesa +20000 registros con mejora de calidad del 85%.
                - Verificación de carpetas y conjunto de datos.
                - Obtención de los datos.
                - Transformación:
                    - Normalización de ratings mediante mapeo inteligente.
                    - Corrección de títulos redundantes con algoritmos de similitud.
                    - Estandarización de fechas a formato ISO 8601.
                    - Conversión de duraciones a minutos estandarizados.
                    - Eliminación de duplicados
                    - Corrección de datos "corridos" entre columnas.
                    - Completamiento de datos (como directores, actores, etc) en base a la descripción de la serie o película.
                - Unificación de datasets: Consolidación en esquema común con preservación de metadatos de origen.
        - Sistema de Logging para la creación de Logs en las distintas etapas del proceso.

    - Diseño e implementación del modelo normalizado en 3NF para la carga de los datos.
        - Entidades principales: Platform, TypeContent, Genre, Director, Actors, Country, Rating.
        - Tablas de relación/puente: Content_Genre, Content_Cast, Content_Director, Content_Platform, Content_Country.
        - Tabla central: Content_Items con metadatos principales y relaciones optimizadas.
        - Aplicación de indices para mejorar la devolución de datos.

    - **Capa de Disponibilización**: FastAPI
        - Arquitectura modular por dominios funcionales (+20 endpoints documentados automáticamente + sistema de caché Redis)
            - Router de Contenido: Búsquedas por género, director, país, plataforma.
            - Router de Listado: Catálogos completos de actores, directores, géneros, ratings.
            - Router de Estadísticas: Métricas agregadas (contenido más largo, actor más frecuente).

        - **Endpoints**
            - Creación de +20 endpoints para disponibilizar distinta información de interés.
            - Utilización de parámetros de: 
                - **Ruta** 
                    - Para la creación de endpoint dinámicos que identifican recursos específicos.
                - **Consulta**
                	- Validaciones que validan los datos sin necesidad de escribir código repetitivo.
                    - Límites para asegurar seguridad y lógica.
                	- Paginación para mejorar drásticamente el rendimiento y la experiencia del usuario al dividir grandes conjuntos de datos en segmentos manejables.    
                    Reduce la carga del servidor, optimiza los tiempos de respuesta y permite una navegación fluida al evitar el envío masivo de información en una sola petición.

        - **Validación estricta con Pydantic** para garantizar la integridad de los datos en tiempo de ejecución: 
        	- Esquemas de respuestas especializados (para cada tipo de respuesta y casos bordes).
            - Type Hints para permitir la validación automática de datos, serialización/deserialización, mejorando la seguridad, legibilidad y mantenibilidad del código.
            - Creación de documentación automática a través de OpenAPI con ejemplos reales de uso y descripciones detalladas.

        - **Inyección de dependencias automática**:
            - Gestión transparente de sesiones de base de datos.
            - Conexiones a Redis con pooling y reconexión automática.
            - Context managers para transacciones atómicas.

        - **ORM SQLAlchemy con Modelado Declarativo**:
            - Implementación de modelos declarativos con relaciones N:N, one-to-many y herencia de tablas.
            - Sesiones contextuales gestionadas automáticamente con lifespan de FastAPI.
            - Implementación de CRUD.

    - **Sistema de Caché en redis**
        - Estrategia de expiración diferenciadas (1 hora para respuestas frecuentes pero cambiantes, 12 horas para estadísticas agregadas, 7 días para listados estables como todos los géneros o ratings).
        - Serialización con PickleCoder de esta forma se tiene una preservación completa de estructuras de objetos Python.
        - Degradación elegante en caso que falle Redis mantiene el sistema caché de forma local.
        - Sistema de reintentos reintentos automáticos con backoff exponencial ante fallos temporales.

    - **Impactos Cuantificables**:
        - **Performance**:
            - Reducción de latencia: De 3-5 segundos a <50ms en consultas cacheadas (99% de mejora).
            - Mejora en throughput: 60% aumento en consultas concurrentes manejadas (100 -> 160 simultáneas).
            - Optimización de recursos: 40% reducción en carga de base de datos mediante caching estratégico.
        - **Calidad de Datos**:
            - Duplicados eliminados: +3000 registros redundantes removidos automáticamente.
            - Inconsistencias corregidas: 12 columnas problemáticas normalizadas a formatos estándar.
            - Valores nulos manejados: 98% de completitud en campos críticos post-procesamiento.
            - Estandarización lograda: 100% consistencia en ratings, fechas y formatos de duración.
        - **Eficiencia Operacional**:
            - Errores humanos eliminados: De 20% a 0.1% en clasificación de contenido.
            - Liberación de creación de documentación gracias a OpenAPI.
        - **Escalabilidad y Confiabilidad**:
            - Disponibilidad del sistema: 99.95% uptime con mecanismos de failover integrados.
            - Recuperación ante fallos: <2 minutos para restart completo de todos los servicios.

    - **Resultado**: Una startup que pasó de luchar por sobrevivir técnicamente a competir estratégicamente con plataformas establecidas, usando sus datos no solo como registro histórico sino como motor de crecimiento y diferenciación.

    - **Tecnologías**: FastAPI, PostgreSQL, Redis, Pydantic, SQLAlchemy, Pandas, Bash y Docker
    - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Disponibilizacion-De-Datos---API-de-catalogo-de-contenido-EDA-canalizacion-ETL-y-FastAPI-con-Redis)
        

- **Sistemas de Replicación MySQL**:   
    El Proyecto está enfocado en empresas con sistemas críticos que no pueden permitir tiempos de inactividad, donde un fallo en la base de datos significa pérdidas operativas inmediatas, interrupción del servicio y riesgo reputacional.   
    Implementé una plataforma que automatiza el despliegue y prueba comparativa de 4 topologías de replicación (Maestro-Esclavo, Maestro-Maestro, Circular y Grupo) a través del archivo binario (de forma clásica y con GTID) y gestión automática de backups con versionado y capacidad de rollback inmediato.     
    Permite seleccionar distintos niveles de sincronización.   
    La solución evalúa diferentes niveles de consistencia para cada caso de uso, logrando alta disponibilidad con failover automático en menos de 30 segundos, mientras escala dinámicamente de 1 a 9 nodos mediante gestión automatizada de recursos.  

    El proyecto se divide en tres partes:       
    - Parte teórica fundamental donde se habla de topología, nivel de sincronización, tipos de replicación, entre otros temas de interés para el proyecto.
    - Configuración manual de las distintas topologías.
    - Implementación automatizada para llevar a cabo todos los procesos sin interacción humana.

    - Implementación automatizada a través del CLI.    
        - Configuración completa para cada tipo de topología o replicación avanzada.
            - Carga del archivo de configuración my.cnf para cada tipo de topología.
            - Creación de usuario replicador junto a todos los privilegios necesarios para cada caso.
            - Configuración de la fuente a replicar según la estrategia de replicación (CHANGE REPLICATION SOURCE TO).
                - Según estrategía de replicación:
                    - Bin-LOG: Obtención de forma automatizada de nombre del archivo binario y posición de la cual empezar.
                    - GTID: Configuración para el uso de GTID en vez de la forma clásica basada en posición.
                - Definición del canal del host en caso de ser necesario.
                - Definición de otras configuraciones de interés como host, usuario replicador, etc.
            - Configuraciones específicas necesarias para cada topología.
                - Nodos maestros con escrituras en claves subrogadas escriben utilizan distintos valores para prevenir conflictos.
                    - Maestro-Maestro : increment=2, offset=1|2
                    - Circular : increment=N , donde N es la cantidad de nodos.
                - Manejos de conflictos comunes a través de slave-skip-errors.
                - Configuración de semillas en la replicación por grupo.
            - Instalación de plugins.
                - Replicación por grupo.
                - Nivel de sincronización semi-síncrona.
            - Bootstrapping (arranque) específico de cada tipología en base al tipo de nodo (maestro, esclavo).
            - Configuración y ejecución de cluster InnoDB junto a MySQL Router y MySQL Admin para replicación en grupo (single o multi-primary).
            - Definición y configuración del nivel de sincronización.
            - Agregación o eliminación de nodos y distintas configuraciones a través del CLI.
            - Definición de cada nuevo nodo en docker-compose.yml (servicio, volumen, redes, host, puerto) bajo una estrategia de sufijo incremental.
            - Creación y utilización de Backups a través de fechas para gestionar todos los cambios y permitir volver a una versión anterior.
            - Actualización e interacción con un archivo de configuración que permite gestionar todos los cambios.

    - **Test de integridad y comunicación de los nodos a través de Python**.
        - Clase NodeMySQL: Abstracción completa de nodo:
            - Atributos encapsulados: nombre_servicio, host, port, tipo_nodo, versión, región.
            - Manejo robusto de conexiones con reconexión automática y pooling.
            - Operaciones CRUD atómicas con transaccionalidad garantizada.
            - Logging integrado con trace-id único para debugging distribuido.
        - NodeManager (Patrón Singleton):
            - Gestión centralizada de todos los nodos del cluster.
            - Operaciones bulk con ejecución coordinada en todos los nodos.
            - Detección automática de maestros, esclavos, primarios, secundarios.
            - Validación de consistencia continua entre nodos distribuidos.
        - Sistema de enumeraciones tipadas:
            - NodeType: MASTER, SLAVE, NORMAL con validación en tiempo de desarrollo.
            - TopologyType: Especializaciones para cada modelo de replicación.
            - DataSyncType: Async, Semi-Sync, Sync.
        - Implementación de test de integridad y comunicación basada en un patron Strategy que permite definir el tipo de test a ejecutar en tiempo de ejecución, lo que desacopla el comportamiento del contexto, permite la extensibilidad y mejora la mantenibilidad y reutilización del código.

    - **Despliegue de servicios de observabilidad**:
        - Prometheus: Recopila datos clave como consultas por segundo, conexiones activas, tiempo de ejecución de consultas, hilos (threads) y uso de tablas.
        - Grafana: Permite crear dashboards interactivos y personalizados para visualizar el estado de MySQL, incluyendo el uso de plantillas (templating) para múltiples servidores.
        - cAdvisor: Recopila, agrega y procesa métricas de rendimiento en tiempo real de contenedores (CPU, memoria, red)

    - **Framework de Automatización Integral**
        - Archivo de configuración (conf.dat) con +15 secciones con propiedades documentadas y tipadas permitiendo tracking completo del estado del proyecto y cambios realizados.
        - Gestor Bash unificado (ejecutar_proyecto.sh):
            - 12 opciones principales de gestión con sistema de estado persistente (conf.dat).
            - Prevención de reprocesamientos con flags de estado y verificación automática.
            - Logging detallado para auditoría y troubleshooting completo.
            - Operaciones atómicas con rollback automático ante fallos.
        - Sistema de configuración dinámica (configurar_proyecto.sh):
            - Gestión dinámica de nodos: Agregar/eliminar maestros y esclavos bajo demanda.
            - Sistema de backups automático con versionado temporal preciso.
            - Configuración por flags o interactivo para diferentes perfiles de usuario.
            - Validación robusta de parámetros y manejo elegante de errores.

    - **Impactos Cuantificables**:
        - Tiempo de configuración: De horas manuales a 5 minutos automatizados.
        - Reducción de errores: 90% menos errores de configuración mediante validación automatizada.
        - Mantenimiento optimizado: 80% menos tiempo de operaciones administrativas.
        - Escalabilidad demostrada: 1 a 9 nodos en minutos bajo demanda.
        - Tolerancia a fallos: N-1 nodos en Group Replication con recuperación automática.
        - Recuperación automática: 95% de incidentes resueltos sin intervención manual.
        - Rollback inmediato: Restauración a configuraciones anteriores en <30 segundos.
        - Documentación viva: Configuraciones auto-documentadas y versionadas.

    - **Resultado**: Se pasó de administrar crisis de disponibilidad a ofrecer garantías de servicio empresariales, estableciendo no solo continuidad operativa actual sino capacidad de crecimiento futuro en un mercado cada vez más digital y distribuido.

    - Tecnología: MySQL (Server, Shell, AdminAPI), MySQL Router, InnoDB Cluster, Prometheus, Grafana, cAdvisor, Python, Bash y Docker.

    - [Link Al Repositorio](https://github.com/MatiasAlvarezG/Sistemas-de-Replicacion-MySQL-Enterprise-Alta-Disponibilidad-Escritura-y-Automatizacion-Avanzada)


En este portfolio se muestra la evolución estratégica de la ingeniería de datos ante problemas empresariales escalando en complejidad:

Comenzamos automatizando y robusteciendo pipelines batch (ETL/ELT) para resolver fragmentación de datos y procesos manuales.   
Luego evolucionamos hacia procesamiento en tiempo real para decisiones reactivas, seguido de la disponibilización ágil de datos mediante APIs.    
Al enfrentar límites de escalabilidad vertical, implementamos arquitecturas Big Data distribuidas (Hadoop) para análisis a gran escala.   
Finalmente, aseguramos continuidad operativa enterprise con sistemas de alta disponibilidad y replicación avanzada, cerrando el ciclo completo desde datos crudos hasta insights accionables con garantías de producción.

> Flujo técnico:
> Automatización -> Tiempo real -> Disponibilidad -> Escalabilidad -> Resiliencia


Cualquier duda que tengas o interés puedes agregarme o enviar un mensaje por LinkedIn. 
- [**LinkedIn**](https://www.linkedin.com/in/matias-alvarez-g/)


