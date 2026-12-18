# Sistema de Evaluación — prototipo académico

Prototipo académico para registrar casos, responder un cuestionario de doce indicadores, consultar evaluaciones y estudiar modelos de Machine Learning con datos públicos y sintéticos. Integra React, Spring Boot, PostgreSQL y FastAPI.

> **Alcance y uso responsable:** el índice V1–V12 es una simulación académica generada con datos sintéticos. No predice feminicidio ni violencia futura, no representa una probabilidad individual validada y no debe usarse para tomar decisiones de protección o intervención en casos reales. El análisis ENDES es retrospectivo y exploratorio; tampoco permite predecir un feminicidio futuro.

## Contenido

- [Objetivo y componentes](#objetivo-y-componentes)
- [Flujo de evaluación](#flujo-de-evaluación)
- [Investigación de Machine Learning](#investigación-de-machine-learning)
- [Base de datos y seguridad](#base-de-datos-y-seguridad)
- [Requisitos](#requisitos)
- [Instalación y ejecución en Windows](#instalación-y-ejecución-en-windows)
- [Endpoints principales](#endpoints-principales)
- [Pruebas](#pruebas)
- [Documentación adicional](#documentación-adicional)
- [Limitaciones](#limitaciones)

## Objetivo y componentes

El sistema permite gestionar casos y sus respuestas, consultar evaluaciones según permisos y desarrollar experimentos académicos de clasificación. La aplicación operativa y los experimentos de ML tienen propósitos distintos.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `frontend/` | React, Vite y JavaScript | Inicio de sesión por sesión Spring, paneles, registro progresivo V1–V12, historial, estadísticas, administración e investigación académica |
| `backend/` | Java y Spring Boot | API, autenticación, autorización por propietario/rol, validación, lógica de casos y evaluaciones, persistencia e informes imprimibles desde el resultado |
| PostgreSQL | PostgreSQL y Flyway | Usuarios, casos, respuestas, evaluaciones, resultados y auditoría |
| `ml-service/` | Python y FastAPI | Investigación ENDES D107 y endpoint separado para la simulación sintética V1–V12 |

## Estructura

```text
sistema-feminicidio/
├── frontend/       # Aplicación React
├── backend/        # API Spring Boot y migraciones Flyway
└── ml-service/     # API FastAPI, experimentos, artefactos locales y documentación ML
```

## Flujo de evaluación

1. El usuario inicia sesión con una cuenta activa.
2. Registra el caso y responde las doce preguntas con las opciones disponibles.
3. Spring Boot valida y guarda el caso, las respuestas y la evaluación asociada en PostgreSQL.
4. Para la demostración académica, Spring envía V1–V12 a FastAPI.
5. FastAPI ejecuta el modelo sintético y devuelve un índice experimental de 0 a 100.
6. Spring guarda el resultado asociado a la evaluación, y la aplicación permite consultarlo desde la pantalla de resultado y el historial.

Si el servicio ML falla, no debe mostrarse un valor ficticio como si fuera una predicción. Las respuestas guardadas pueden permanecer disponibles para reintentar el procesamiento. El índice es solo la salida del modelo sintético descrito abajo.

## Investigación de Machine Learning

El repositorio conserva dos trabajos separados:

### Comparación exploratoria de seis algoritmos

Se compararon Árbol de Decisión, K-Nearest Neighbors (KNN), Regresión Logística, Random Forest, Support Vector Machine (SVM) y XGBoost. En los resultados documentados, XGBoost tuvo el mayor PR-AUC medio de validación cruzada (0.9617), mientras que Regresión Logística obtuvo un PR-AUC mayor en el conjunto de prueba (0.9623 frente a 0.9609 de XGBoost). La diferencia es pequeña y no valida ninguno de los modelos para uso real.

La [gráfica comparativa](docs/model_comparison.png) acompaña el análisis. La metodología, las métricas y sus límites están en [`docs/model_results.md`](docs/model_results.md).

### Experimento retrospectivo ENDES D107

Este análisis estudia una variable retrospectiva de violencia severa reportada en la encuesta. No representa feminicidio ni un resultado futuro. Las métricas son exploratorias; no equivalen a una estimación oficial que incorpore el diseño complejo de encuesta ni a una evaluación de equidad.

La auditoría de datos, el diccionario de variables y las limitaciones están documentados en [`docs/data_audit.md`](docs/data_audit.md), [`docs/feature_dictionary.md`](docs/feature_dictionary.md) y [`docs/model_results.md`](docs/model_results.md). Los archivos originales del INEI se mantienen fuera del repositorio cuando corresponde; no se deben asumir incluidos en una descarga del código.

### Simulación sintética V1–V12

El modelo demostrativo se entrenó con 12,000 filas sintéticas y una semilla fija. La etiqueta proviene de una regla artificial documentada que combina las respuestas afirmativas y “No estoy segura”; XGBoost aprende esa regla fabricada para el experimento. El índice mostrado deriva de la salida del modelo y se escala a 0–100; no es una probabilidad calibrada ni un riesgo real.

La definición reproducible y las advertencias están en [`docs/synthetic_model.md`](docs/synthetic_model.md). Las preguntas deben conservar el significado aprobado para el proyecto; no se debe inferir el significado de V1–V12 únicamente a partir de nombres técnicos.

## Base de datos y seguridad

El backend usa PostgreSQL para persistir usuarios, casos, detalles del cuestionario, evaluaciones, resultados de simulación y auditoría. Flyway administra migraciones versionadas; el proyecto conserva compatibilidad con los registros existentes.

- Configura valores locales mediante `backend/.env` a partir de `backend/.env.example`.
- No publiques archivos `.env`, contraseñas, datos personales ni conjuntos de datos originales.
- El acceso a casos está sujeto a autenticación, rol y autorización.
- No registres en logs nombres, respuestas sensibles ni otros datos personales.
- No borres ni recrees la base de datos para iniciar la aplicación.

## Requisitos

- Git
- Java 25
- PostgreSQL instalado y en ejecución
- Node.js y npm
- Python 3.14

## Instalación y ejecución en Windows

Abre una terminal en la carpeta `sistema-feminicidio`. Inicia PostgreSQL y ejecuta los servicios en **terminales separadas**.

### 1. PostgreSQL y configuración local

Si aún no existe la base, créala una sola vez desde pgAdmin o `psql`:

```sql
CREATE DATABASE sistema_feminicidio;
```

Configura `backend/.env` siguiendo `backend/.env.example`, con los valores de tu instalación local. No compartas ese archivo. Al iniciar Spring Boot, Flyway aplica las migraciones pendientes; no borres `flyway_schema_history` ni los datos existentes.

### 2. FastAPI y el modelo sintético

La primera vez, prepara el entorno e instala dependencias:

```powershell
cd .\ml-service
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-lock.txt
```

Si PowerShell no permite activar el entorno, puedes invocar directamente `.venv\Scripts\python.exe`.

Entrena el artefacto sintético local si no existe todavía:

```powershell
python .\scripts\train_synthetic_v1_v12.py
```

Los artefactos se generan localmente en `ml-service/artifacts/` y están excluidos de Git. Inicia FastAPI:

```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Comprueba `http://127.0.0.1:8000/health`; la documentación OpenAPI está en `http://127.0.0.1:8000/docs`.

### 3. Spring Boot

En una segunda terminal, desde `sistema-feminicidio`:

```powershell
cd .\backend
.\mvnw.cmd spring-boot:run
```

La configuración actual usa el puerto `8080`. Flyway aplica migraciones pendientes al arrancar; no es necesario ejecutarlas manualmente. La cuenta de administración inicial, si se necesita, se configura localmente mediante las variables de bootstrap descritas en la configuración del backend. No se publican credenciales de demostración.

### 4. Frontend

En una tercera terminal:

```powershell
cd .\frontend
npm ci
npm run dev
```

`npm ci` se usa al preparar una copia nueva o cuando cambien las dependencias; en arranques posteriores normalmente basta `npm run dev`. Abre la dirección local que muestre Vite, normalmente `http://localhost:5173`. La API usa `http://localhost:8080/api` por defecto; `VITE_API_BASE_URL` permite cambiarla localmente si corresponde.

### Arranques posteriores

Con PostgreSQL activo y dependencias ya instaladas, abre tres terminales en `sistema-feminicidio` y ejecuta, respectivamente:

```powershell
cd .\ml-service
.\.venv\Scripts\Activate.ps1
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

```powershell
cd .\backend
.\mvnw.cmd spring-boot:run
```

```powershell
cd .\frontend
npm run dev
```

## Endpoints principales

| Área | Endpoints de referencia |
|---|---|
| Sesión | `GET /api/auth/csrf`, `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/logout` |
| Casos | `GET /api/casos`, `GET /api/casos/{id}`, `POST /api/casos/registro-completo` |
| Evaluaciones | `GET /api/casos/{casoId}/evaluaciones`, `POST/GET /api/evaluaciones/{evaluacionId}/simulacion` |
| Panel | `GET /api/dashboard/resumen` |
| Administración | `/api/admin/usuarios`, `/api/admin/auditoria` |
| Estado ML | `GET /api/system/ml-service` |
| FastAPI | `GET /health`, `POST /experimental/simulate-v1-v12`, `POST /experimental/classify-d107`, `/docs` |

## Pruebas

Ejecuta desde `sistema-feminicidio`:

```powershell
cd .\backend
.\mvnw.cmd test
```

```powershell
cd ..\frontend
npm run build
```

```powershell
cd ..\ml-service
.\.venv\Scripts\python.exe -m pytest -q tests
```

Algunas pruebas de integración requieren PostgreSQL de desarrollo y FastAPI activos. No uses datos reales de atención para pruebas académicas.

## Documentación adicional

- [`docs/data_audit.md`](docs/data_audit.md): auditoría de los datos de investigación.
- [`docs/feature_dictionary.md`](docs/feature_dictionary.md): diccionario de variables.
- [`docs/model_results.md`](docs/model_results.md): metodología y resultados de la comparación.
- [`docs/synthetic_model.md`](docs/synthetic_model.md): generación y limitaciones de V1–V12.
- [`frontend/`](frontend/), [`backend/`](backend/) y [`ml-service/`](ml-service/): código fuente de cada componente.

## Limitaciones

- El modelo V1–V12 aprende una regla artificial construida sobre datos sintéticos.
- Su índice no predice feminicidio ni estima una probabilidad individual real.
- ENDES D107 es una variable retrospectiva y no un desenlace futuro de feminicidio.
- Los resultados exploratorios no demuestran validez clínica, prospectiva, externa ni impacto en decisiones reales.
- Un uso real requeriría datos adecuados, evaluación ética, validación especializada y protocolos institucionales; este prototipo no está validado para ese propósito.
