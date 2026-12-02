# Reestructuración de un Pipeline para la Predicción de Enfermedades Comunes y Huérfanas

## 1. Introducción

A partir de la propuesta inicial, en la que se plantea un pipeline orientado a la predicción de enfermedades a partir de los síntomas de los pacientes, en esta etapa se busca reestructurar dicho pipeline, incorporando los conceptos de MLOps, con el propósito de garantizar la reproducibilidad, trazabilidad, automatización, despliegue y mantenimiento del modelo a lo largo de su ciclo de vida. La propuesta conserva las etapa del pipeline original pero se amplia su alcance incorporando procesos y tecnología que facilitaran su implementación en un entorno real.

## 2. Objetivos

### 2.1. Objetivo general

Diseñar un pipeline para la predicción de enfermedades comunes y huérfanas a partir de historias clínicas.

### 2.2. Objetivos específicos

- Definir estrategias de aprendizaje según la disponibilidad de datos.
- Garantizar reproducibilidad del pipeline.
- Automatizar los procesos de entrenamiento, evaluación y despliegue.
- Permitir la ejecución local y remota del modelo.
- Establecer mecanismos de monitoreo y reentrenamiento.

## 3. Alcance de la propuesta

El proyecto consiste en el diseño de un pipeline que cubra desde la recolección de datos hasta el monitoreo y actualización en producción. El sistema servirá como una herramienta de apoyo para la toma de decisiones clínicas, proporcionando un posible diagnóstico según los síntomas del paciente. Este no sustituirá el papel del medico en el diagnóstico real. 

## 4. Definición y suposiciones del problema

Se plantea un problema de clasificación multiclase mediante aprendizaje supervisado, considerando inicialmente un diagnóstico principal por registro clínico. El modelo generará una lista de posibles enfermedades junto con sus probabilidades estimadas, permitiendo al médico considerar diferentes alternativas. En caso de que los datos incluyan múltiples diagnósticos simultáneos por paciente, se deberá evaluar un enfoque de clasificación multietiqueta.

### 4.1. Variables

| Tipo | Variables |
|---|---|
| Demográficas | Edad y sexo. |
| Clínicas | Síntomas, temperatura, intensidad y duración de los síntomas. |
| Complementarias | Antecedentes médicos y resultados de exámenes disponibles al momento de la consulta. |
| Variable objetivo | Diagnóstico confirmado. |

El diagnóstico confirmado será utilizado durante el entrenamiento y la evaluación. Durante la predicción, el médico ingresará únicamente la información clínica disponible. El modelo devolverá una lista de posibles enfermedades con sus probabilidades estimadas, indicando cuando exista un nivel de incertidumbre elevado.

### 4.2. Suposiciones e implicaciones

| Suposición | Implicación |
|---|---|
| Existen registros clínicos históricos con diagnósticos confirmados. | Aplicar aprendizaje supervisado. |
| Las enfermedades huérfanas tienen menos registros. | Estrategias de aprendizaje para datos escasos. |
| Los datos provienen de diferentes instituciones. | Se requiere estandarización. |
| Las historias clínicas contiene información sensible. | Se requiere cifrado, seudonimización y control de acceso. |
| Los datos se actualizan. | Se requiere versionamiento y automatización. |
| Los médicos disponen de diferentes recursos computacionales. | Alternativas de ejecución local y remota. |
| La distribución de los datos puede cambiar. | Monitoreo y evaluación periódica. |
| Los diagnósticos definitivos pueden conocerse después de la predicción. | La evaluación del rendimiento en producción dependerá de la disponibilidad de etiquetas confirmadas. |

## 5. Arquitectura general del pipeline

Se conservan las seis etapas de la propuesta inicial, pero se incorporan herramientas de MLOps para gestionar el ciclo de vida de los datos y del modelo.

### 5.1. Diagrama general

```mermaid
flowchart TD
    A["Fuentes de información clínica"]
    B["1. Recolección y almacenamiento<br/>PostgreSQL - Cloud Storage"]
    C["2. Preparación de datos<br/>Python - Pandas - DVC"]
    D["3. Entrenamiento"]
    E["Enfermedades comunes<br/>Random Forest"]
    F["Enfermedades huérfanas<br/>Transfer Learning"]
    G["4. Evaluación<br/>Scikit-learn - MLflow"]
    H{"¿Cumple los criterios<br/>de aceptación?"}
    I["Registro y aprobación<br/>MLflow"]
    J["5. CI/CD y despliegue<br/>GitHub Actions - Pytest - Docker"]
    K["Ejecución local<br/>Flask - Docker"]
    L["Ejecución remota<br/>Servidor institucional"]
    M["Médico - Consulta y predicción"]
    N["6. Monitoreo<br/>Python - Prometheus - Grafana"]
    O{"¿Requiere<br/>reentrenamiento?"}
    P["Continuar operación"]
    Q["Incorporar nuevos datos"]
    R["Revisar datos y estrategia"]

    A --> B --> C --> D
    D --> E
    D --> F
    E --> G
    F --> G
    G --> H
    H -->|Sí| I
    H -->|No| R
    R --> C
    I --> J
    J --> K
    J --> L
    K --> M
    L --> M
    M --> N --> O
    O -->|No| P
    P --> N
    O -->|Sí| Q
    Q --> B

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef modelo fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef despliegue fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    classDef monitoreo fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef decision fill:#F1F5F9,stroke:#64748B,color:#1E293B

    class A,B,C datos
    class D,E,F,G,I modelo
    class J,K,L,M despliegue
    class N,P,Q,R monitoreo
    class H,O decision
```

*Figura 1. Nueva Arquitectura general del pipeline.


### 5.2. Componentes transversales

| Componente | Tecnología | Función |
|---|---|---|
| Versionamiento de código | Git y GitHub | Control de cambios. |
| Versionamiento de datos | DVC | Trazabilidad de los conjuntos de datos. |
| Gestión de modelos | MLflow | Seguimiento de experimentos y registro de modelos. |
| Orquestación | Apache Airflow | Coordinación del pipeline de datos y entrenamiento. |
| CI/CD | GitHub Actions | Automatización de pruebas y despliegue. |
| Seguridad | IAM y cifrado | Protección de la información clínica. |

### 5.3. Escalabilidad

- Se utilizará Pandas para el procesamiento de datos y Docker para el empaquetado de la aplicación.
- Apache Spark podrá incorporarse si el volumen de datos supera la capacidad de una sola máquina. Kubernetes será una alternativa si se requiere mayor control sobre la infraestructura de despliegue.

## 6. Descripción de las etapas del pipeline

### 6.1. Recolección y almacenamiento de datos

#### Proceso

1. Extraer información de historias clínicas y de los registros de enfermedades huérfanas.
2. Integrar y validar los registros.
3. Seudonimizar los datos antes de almacenarlos en el entorno de Machine Learning.
4. Almacenar los registros estructurados en PostgreSQL y los archivos CSV o Parquet en Google Cloud Storage.
5. Programar cargas periódicas mediante Apache Airflow, incluyendo alertas y reintentos ante fallos.

#### Suposiciones e implicaciones

Se requiere acceso a las fuentes clínicas, la escasez de registros de enfermedades huérfanas hace necesaria la integración de diferentes fuentes y la sensibilidad de los datos exige controles de acceso y mecanismos de protección.

#### Tecnologías y justificación

| Tecnología | Justificación |
|---|---|
| Python | Facilita la extracción e integración de diferentes fuentes. |
| PostgreSQL | Permite organizar y consultar registros estructurados mediante SQL. |
| Google Cloud Storage | Permite almacenar archivos y conjuntos de datos de forma escalable. |
| Apache Airflow | Automatiza las cargas periódicas y facilita el control de fallos. |

#### Diagrama

```mermaid
flowchart TD
    A["Hospitales"]
    B["Historias clínicas"]
    C["Registros de enfermedades huérfanas"]
    D["Extracción e integración<br/>Python + Apache Airflow"]
    E["Validación de registros"]
    F["Seudonimización"]
    G[("PostgreSQL<br/>Registros estructurados")]
    H[("Google Cloud Storage<br/>Archivos y datasets")]
    I["Raw Data"]
    J["Preparación de datos"]

    A --> D
    B --> D
    C --> D
    D --> E --> F
    F --> G
    F --> H
    G --> I
    H --> I
    I --> J

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef proceso fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef seguridad fill:#F1F5F9,stroke:#64748B,color:#1E293B
    classDef almacenamiento fill:#CCFBF1,stroke:#0D9488,color:#134E4A

    class A,B,C,I,J datos
    class D,E proceso
    class F seguridad
    class G,H almacenamiento
```

*Figura 2. Recolección y almacenamiento de datos.

### 6.2. Preparación y procesamiento de datos

#### Proceso

1. Identificar registros duplicados, valores faltantes o inconsistencias en datos.
2. Estandarizar formatos y unidades de medida.
3. Seleccionar las variables disponibles al momento de la predicción.
4. Dividir datos en entrenamiento (70 %), validación (15 %) y prueba (15 %).
5. Aplicar imputación, codificación y escalamiento.
6. Evaluar el desbalance de clases y considerar ponderación de clases o técnicas de sobremuestreo.
7. Almacenar los datos procesados en Google Cloud Storage.

#### Suposiciones e implicaciones

| Suposición | Implicación |
|---|---|
| Registros incompletos o inconsistentes. | Limpieza y validación. |
| Existe desbalance entre enfermedades. | Se requieren estrategias de balanceo apropiadas. |

La distribución 70/15/15 podrá ajustarse según la disponibilidad de datos, especialmente para las enfermedades huérfanas.

#### Tecnologías y justificación

| Tecnología | Justificación |
|---|---|
| Python y Pandas | Facilitan la limpieza y transformación de datos estructurados. |
| Scikit-learn | Permite construir procesos de preprocesamiento reproducibles. |
| Imbalanced-learn | Proporciona técnicas para tratar el desbalance de clases. |
| DVC | Permite identificar las versiones de los datos utilizados. |
| Apache Airflow | Coordina la ejecución de las tareas. |

#### Diagrama

```mermaid
flowchart TD
    A["Raw Data"]
    B["Limpieza y validación"]
    C["Estandarización"]
    D["Selección de variables"]
    E["División por paciente"]

    F["Entrenamiento<br/>70 %"]
    G["Validación<br/>15 %"]
    H["Prueba<br/>15 %"]

    I["Ajuste de transformaciones"]
    J["Tratamiento del desbalance"]
    K["Aplicación de transformaciones"]
    L["Aplicación de transformaciones"]

    M["Versionamiento con DVC<br/>Google Cloud Storage"]
    N["Datos preparados para<br/>entrenamiento y evaluación"]

    A --> B --> C --> D --> E
    E --> F
    E --> G
    E --> H

    F --> I --> J
    G --> K
    H --> L

    I -.-> K
    I -.-> L

    J --> M
    K --> M
    L --> M
    M --> N

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef proceso fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef almacenamiento fill:#CCFBF1,stroke:#0D9488,color:#134E4A

    class A,F,G,H,N datos
    class B,C,D,E,I,J,K,L proceso
    class M almacenamiento
```

*Figura 3. Preparación y procesamiento de datos.

### 6.3. Entrenamiento del modelo

#### Proceso

1. Entrenar un modelo Random Forest como referencia inicial, considerando la ponderación de clases. Este se propone por su capacidad para trabajar con datos estructurados y capturar relaciones no lineales entre las variables clínicas.
2. Evaluar Transfer Learning como estrategia para enfermedades huérfanas, ya que permite aprovechar los conocimientos adquiridos en tareas con datos limitados.
3. Ajustar los hiperparámetros utilizando el conjunto de validación.
4. Registrar los parámetros y métricas mediante MLflow.
5. Seleccionar el modelo candidato para la evaluación final.

#### Suposiciones e implicaciones

| Suposición | Implicación |
|---|---|
| Disponibilidad de datos para enfermedades comunes. | Permite entrenar modelos supervisados convencionales. |
| Registros de enfermedades huérfanas son limitados. | Requiere evaluar estrategias de aprendizaje con pocos datos. |
| Modelo preentrenado compatible con los datos clínicos. | Permite considerar Transfer Learning. |

#### Tecnologías y justificación

| Tecnología | Justificación |
|---|---|
| Scikit-learn | Permite entrenar Random Forest y ajustar sus hiperparámetros. |
| PyTorch | Permite adaptar modelos neuronales preentrenados mediante Transfer Learning. |
| MLflow | Facilita el seguimiento y la comparación de experimentos. |
| DVC | Identifica la versión de los datos utilizados en cada entrenamiento. |
| Apache Airflow | Automatiza la ejecución de las tareas de entrenamiento. |

#### Diagrama

```mermaid
flowchart TD
    A["Datos de entrenamiento"]
    B["Estrategias de aprendizaje"]
    C["Random Forest"]
    D["Transfer Learning"]
    E["Ponderación de clases"]
    F["Modelo preentrenado compatible"]
    G["Ajuste de hiperparámetros"]
    H["Validación de modelos"]
    I["Registro de experimentos<br/>MLflow"]
    J["Selección del modelo candidato"]
    K["Evaluación final"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> G
    G --> H --> I --> J --> K

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef modelo fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef registro fill:#CCFBF1,stroke:#0D9488,color:#134E4A

    class A datos
    class B,C,D,E,F,G,H,J,K modelo
    class I registro
```

*Figura 4. Entrenamiento del modelo.

### 6.4. Evaluación y registro del modelo

#### Proceso

1. Evaluar el modelo seleccionado utilizando el conjunto de prueba y calcular métricas de rendimiento.
2. Analizar los errores de clasificación.
3. Verificar el cumplimiento de los criterios de aceptación, si no cumple se revisan los datos y su entrenamiento.
4. Registrar y versionar el modelo aprobado mediante MLflow Model Registry.

#### Métricas de evaluación

| Métrica | Justificación |
|---|---|
| Precisión | Permite identificar qué proporción de las predicciones de una enfermedad es correcta. |
| Recall | Mide la capacidad del modelo para identificar los casos reales de cada enfermedad. |
| F1-Score | Evalúa el rendimiento dando la misma importancia a cada enfermedad. |
| Matriz de confusión | Permite identificar qué enfermedades tiende a confundir el modelo. |
| Brier Score | Permite evaluar la calidad de las probabilidades estimadas. |

#### Suposiciones e implicaciones

| Suposición | Implicación |
|---|---|
| Los errores tienen diferentes consecuencias clínicas. | Se requiere analizar los falsos negativos y positivos por enfermedad. |
| El modelo será utilizado como apoyo clínico. | Se requiere validación clínica y aprobación humana antes del despliegue real. |

#### Tecnologías y justificación

| Tecnología | Justificación |
|---|---|
| Scikit-learn | Permite calcular las métricas de evaluación y analizar los errores de clasificación. |
| MLflow Tracking | Permite almacenar y consultar los resultados de los experimentos. |
| MLflow Model Registry | Permite gestionar las versiones y el estado de aprobación de los modelos. |
| Apache Airflow | Coordina la ejecución de la evaluación y el registro de resultados. |

#### Diagrama

```mermaid
flowchart TD
    A["Modelo candidato"]
    B["Conjunto de prueba"]
    C["Evaluación del modelo"]
    D["Métricas generales y por enfermedad"]
    E["Análisis de errores y revisión clínica"]
    F{"¿Cumple los criterios<br/>de aceptación?"}
    G["Revisar datos y entrenamiento"]
    H["Aprobación del modelo"]
    I["MLflow Model Registry"]
    J["Despliegue"]

    A --> C
    B --> C
    C --> D --> E --> F
    F -->|No| G
    F -->|Sí| H --> I --> J

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef modelo fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef registro fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    classDef decision fill:#F1F5F9,stroke:#64748B,color:#1E293B

    class B datos
    class A,C,D,E,G,H modelo
    class I,J registro
    class F decision
```

*Figura 5. Evaluación y registro del modelo.

### 6.5. Despliegue y CI/CD

#### Proceso

1. Recuperar el modelo aprobado desde MLflow Model Registry e integrar sus transformaciones en una API desarrollada con Flash
2. Ejecutar pruebas automatizadas mediante Pytest y GitHub Actions.
3. Construir una imagen Docker con el modelo, la aplicación y sus dependencias.
4. Publicar la imagen versionada en GitHub Container Registry (GHCR), siempre que las pruebas sean satisfactorias.
5. Desplegar la imagen en el entorno autorizado (local o remota)

#### Suposiciones e implicaciones

| Suposición | Implicación |
|---|---|
| Se dispone de diferentes recursos computacionales. | Alternativa de ejecución local y remota. |
| Infraestructura institucional para la ejecución remota. | No se requiere una plataforma externa. |
| El código y el modelo pueden actualizarse. | Se requiere automatizar las pruebas y controlar las versiones desplegadas. |
| Información clínica sensible. | Se requiere autenticación, cifrado y control de acceso. |

#### Tecnologías y justificación

| Tecnología | Justificación |
|---|---|
| Flask | Permite exponer el modelo mediante una API REST. |
| Pytest | Permite verificar el funcionamiento de la aplicación antes del despliegue. |
| Docker | Garantiza un entorno consistente y portable. |
| GitHub Actions | Automatiza los procesos de integración y despliegue continuo (CI/CD). |
| GitHub Container Registry (GHCR) | Permite almacenar y distribuir imágenes Docker versionadas. |
| MLflow Model Registry | Permite identificar y recuperar la versión aprobada del modelo. |

#### Diagrama

```mermaid
flowchart TD
    A["Modelo aprobado<br/>MLflow"]
    B["API Flask"]
    C["GitHub Actions"]
    D["Pruebas automatizadas<br/>Pytest"]
    E{"¿Pruebas exitosas?"}
    F["Corregir errores"]
    G["Construcción de imagen Docker"]
    H["Publicación en GHCR"]
    I["Ejecución local<br/>Equipo del médico"]
    J["Ejecución remota<br/>Servidor institucional"]
    K["Consulta médica"]
    L["Monitoreo"]

    A --> B --> C --> D --> E
    E -->|No| F
    F --> B
    E -->|Sí| G --> H
    H --> I
    H --> J
    I --> K
    J --> K
    K --> L

    classDef modelo fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef despliegue fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    classDef decision fill:#F1F5F9,stroke:#64748B,color:#1E293B
    classDef monitoreo fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B modelo
    class C,D,F,G,H,I,J,K despliegue
    class E decision
    class L monitoreo
```

*Figura 6. Despliegue y CI/CD.


### 6.6. Monitoreo y reentrenamiento

#### Proceso

1. Monitorear disponibilidad de la API, los tiempos de respuesta y los errores de ejecución.
2. Evaluar el rendimiento del modelo de manera periódica y generar alertas cuando se detecten cambios significativos.
3. Agregar nuevos registros y realizar reentrenamiento mediante Apache Airflow.
4. Evaluar nuevo modelo en MLflow.
5. Desplegar la nueva versión mediante GitHub Actions.

#### Suposiciones e implicaciones

| Suposición | Implicación |
|---|---|
| Se incorporan nuevos registros. | Posibilidad de actualizar el modelo. |
| Los diagnósticos confirmados no siempre están disponibles inmediatamente. | La evaluación del rendimiento se puede retrasar. |

#### Tecnologías y justificación

| Tecnología | Justificación |
|---|---|
| Prometheus | Permite recopilar métricas operativas de la aplicación. |
| Grafana | Facilita la visualización de indicadores y la generación de alertas. |
| Python | Permite analizar cambios en los datos y calcular métricas del modelo. |
| Apache Airflow | Coordina las tareas de evaluación y reentrenamiento. |
| DVC | Permite versionar los nuevos conjuntos de datos. |
| MLflow | Permite comparar y registrar las nuevas versiones del modelo. |
| GitHub Actions | Automatiza el despliegue de las versiones aprobadas. |

#### Diagrama

```mermaid
flowchart TD
    A["Modelo en producción"]
    B["Monitoreo operativo<br/>Prometheus - Grafana"]
    C["Monitoreo de datos y rendimiento<br/>Python"]
    D{"¿Se detectan cambios<br/>o pérdida de rendimiento?"}
    E["Continuar operación"]
    F["Generar alerta y revisar"]
    G{"¿Requiere reentrenamiento?"}
    H["Incorporar y versionar datos<br/>DVC"]
    I["Reentrenamiento<br/>Apache Airflow"]
    J["Evaluación y aprobación"]
    K{"¿Cumple los criterios?"}
    L["Registro del modelo<br/>MLflow"]
    M["Despliegue<br/>GitHub Actions"]
    N["Mantener modelo actual"]

    A --> B
    A --> C
    B --> D
    C --> D
    D -->|No| E
    E --> A
    D -->|Sí| F --> G
    G -->|No| E
    G -->|Sí| H --> I --> J --> K
    K -->|No| N
    N --> A
    K -->|Sí| L --> M --> A

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef modelo fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef despliegue fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    classDef monitoreo fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef decision fill:#F1F5F9,stroke:#64748B,color:#1E293B

    class H datos
    class I,J,L modelo
    class A,M despliegue
    class B,C,E,F,N monitoreo
    class D,G,K decision
```

*Figura 7. Monitoreo y reentrenamiento.
