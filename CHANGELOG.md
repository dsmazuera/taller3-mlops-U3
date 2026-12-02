# CHANGELOG

## Reestructuración del pipeline bajo MLOps

### 1. Descripción de la reestructuración

Se conservan las seis etapas del pipeline original, sin embargo, se incorporan prácticas de MLOps orientadas a la automatización, reproducibilidad, trazabilidad, despliegue y mantenimiento del modelo durante su ciclo de vida.

### 2. Cambios realizados respecto a la propuesta inicial

| Etapa | Cambios incorporados | Justificación |
|---|---|---|
| Recolección y almacenamiento de datos | PostgreSQL, Google Cloud Storage, validación de datos, seudonimización y automatización mediante Apache Airflow. | Facilitar la integración, almacenamiento y protección de los datos clínicos. |
| Preparación y procesamiento de datos | Estandarización de información, tratamiento del desbalance de clases. | Mejorar la calidad de los datos, evitar la fuga de información y garantizar la reproducibilidad. |
| Entrenamiento del modelo | Seguimiento de experimentos mediante MLflow, ajuste de hiperparámetros y automatización mediante Apache Airflow. | Facilitar la comparación, trazabilidad y reproducibilidad de los modelos. |
| Evaluación modelo | Métricas por enfermedad, F1-Score Macro, calibración de probabilidades. | Evaluar el rendimiento considerando el desbalance de clases y los riesgos asociados a los errores de clasificación. |
| Despliegue y CI/CD | Pruebas mediante Pytest, automatización con GitHub Actions, publicación de imágenes Docker en GHCR y definición de ambientes de ejecución local y remota. | Automatizar el despliegue y facilitar el acceso al modelo según los recursos disponibles. |
| Monitoreo y reentrenamiento | Prometheus, Grafana, detección de Data Drift, monitoreo del rendimiento y reentrenamiento controlado. | Identificar fallos, cambios en los datos y disminuciones en el rendimiento del modelo. |

### 3. Cambios generales

- Suposiciones e implicaciones.
- Variables de entrada y la variable objetivo.
- Justificación de las tecnologías seleccionadas.
- Control de versiones del código, los datos y los modelos.
- Automatización de procesos mediante Apache Airflow y GitHub Actions.
- Definición de medidas de seguridad y privacidad de los datos sensibles.
- Ejecución local y remota.

### 4. Elementos que se mantienen

- Predicción de posibles enfermedades a partir de la información clínica.
- Diferenciación entre enfermedades comunes y huérfanas según la disponibilidad de datos.
- Random Forest y Transfer Learning como estrategias de aprendizaje propuestas.
- Uso de Flask y Docker.
- Las seis etapas principales del pipeline.
- El modelo como herramienta de apoyo para la toma de decisiones médicas.

### 5. Comparación de los diagramas del pipeline

#### 5.1. Pipeline original - Taller 1

```mermaid
flowchart TD

    A["1. Recolección de datos<br/>Información de pacientes"]
    B["2. Preparación de datos<br/>Limpieza y transformación"]
    C["3. Entrenamiento del modelo"]
    C1["Enfermedades comunes<br/>Random Forest"]
    C2["Enfermedades huérfanas<br/>Transfer Learning"]
    D["4. Evaluación del modelo<br/>Métricas de clasificación"]
    E["5. Despliegue<br/>Flask y Docker"]
    F["6. Monitoreo y reentrenamiento"]

    A --> B --> C
    C --> C1
    C --> C2
    C1 --> D
    C2 --> D
    D --> E --> F

    classDef datos fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef modelo fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef despliegue fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    classDef monitoreo fill:#FEF3C7,stroke:#D97706,color:#78350F

    class A,B datos
    class C,C1,C2,D modelo
    class E despliegue
    class F monitoreo
```

*Figura 1. Propuesta inicial del pipeline.*

#### 5.2. Pipeline reestructurado - Taller 3

```mermaid
flowchart TD

    A["Fuentes de información clínica"]

    B["1. Recolección y almacenamiento<br/>Python - PostgreSQL - Google Cloud Storage"]

    C["2. Preparación y procesamiento<br/>Python - Pandas - DVC"]

    D["3. Entrenamiento del modelo<br/>Apache Airflow - MLflow"]

    E["Random Forest<br/>Scikit-learn"]

    F["Transfer Learning<br/>PyTorch"]

    G["4. Evaluación del modelo<br/>Métricas de clasificación - MLflow"]

    H{"¿Cumple los criterios<br/>de aceptación?"}

    I["Aprobación y registro<br/>MLflow Model Registry"]

    J["5. CI/CD<br/>GitHub Actions - Pytest"]

    S["Construcción y publicación<br/>Docker - GHCR"]

    K["Ejecución local<br/>Flask - Docker"]

    L["Ejecución remota<br/>Flask - Docker - Servidor institucional"]

    M["Consulta médica<br/>Predicción de posibles enfermedades"]

    N["6. Monitoreo<br/>Python - Prometheus - Grafana"]

    O{"¿Requiere<br/>reentrenamiento?"}

    P["Continuar operación"]

    Q["Validar e incorporar nuevos datos"]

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

    I --> J --> S

    S --> K
    S --> L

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

    class A,B,C,Q datos
    class D,E,F,G,I,R modelo
    class J,S,K,L,M despliegue
    class N,P monitoreo
    class H,O decision
```

*Figura 2. Pipeline reestructurado bajo el enfoque de MLOps.*
