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


