# 🔐 Local Anonymizer

> Herramienta local y portable para anonimizar datasets clínicos antes de compartirlos en la fase post-Datathon InCa y en los pilotos del proyecto TSI.

**[🇬🇧 English](../README.md) · [🇨🇦 Català](README.ca.md)**

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.156-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://docker.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](../LICENSE)

---

## ¿Qué es?

Una aplicación web **desplegable en local con un único comando Docker** que permite a cualquier centro sanitario:

1. Cargar un CSV de datos clínicos en formato largo estándar
2. Clasificar las variables como cuasi-identificadores o no identificativas
3. Definir generalizaciones para cada cuasi-identificador
4. Aplicar **k-anonimidad** con supresión de registros no conformes
5. Descargar el dataset anonimizado y un **informe completo** para el Delegado de Protección de Datos

Ningún dato sale del servidor. Todo se ejecuta en local, sin dependencia de servicios externos.

---

## Inicio rápido

### Opción A — Fichero del SharePoint del proyecto (recomendada, con o sin internet)

Descarga `local-anonymizer-4.4.0.tar.gz` de la carpeta de la herramienta y, desde una terminal en la carpeta del fichero (Linux o Windows, equipo x86-64 con Docker):

```bash
docker load -i local-anonymizer-4.4.0.tar.gz
docker run -d --name local-anonymizer --restart unless-stopped -p 127.0.0.1:8092:8000 ghcr.io/ps7pep/local-anonymizer:4.4.0
# → http://localhost:8092
```

Para pararla: `docker rm -f local-anonymizer`. Para actualizar, ejecuta antes ese mismo comando y repite los pasos con la versión nueva. Si en el equipo sigue la herramienta del Datathon, quítala antes (`docker rm -f datathon-anonymizer`): usa el mismo puerto.

### Opción B — Desde el repositorio (requiere internet)

```bash
# 1. Clona el repositorio
git clone https://github.com/Ps7Pep/local-anonymizer.git
cd local-anonymizer

# 2. Arranca la aplicación
docker compose up --build -d

# 3. Abre el navegador
# → http://localhost:8092
```

Para detener:

```bash
docker compose down
```

> **Puerto y acceso por red**: por defecto la app solo escucha en la propia máquina (`"127.0.0.1:8092:8000"` en `docker-compose.yml`). Para cambiar el puerto, modifica `8092`. Si la herramienta corre en un servidor y se accede desde otro equipo, cambia el mapeo a `"8092:8000"` — deliberadamente y solo en una red interna de confianza: la app no tiene autenticación. Con `docker run`, usa `-p 127.0.0.1:8092:8000`.
>
> **Duración de la sesión**: los datos solo viven en memoria y se descartan tras 120 minutos de inactividad (`SESSION_TTL_MINUTES` en `docker-compose.yml`), o al momento con «Nueva sesión».

---

## Datasets de ejemplo

Si quieres probar la herramienta antes de utilizar tus propios datos, `sample_data/` contiene datasets sintéticos construidos sobre el **catálogo CCI-SNS** (5 dominios, las 42 variables activas con sus categorías provisionales; copia en `catalogo_cci_sns/`). Hay **un dataset por línea asistencial** — poblaciones independientes, así que cada uno es una sesión distinta:

| Línea | Fichero único | Pacientes | Perfil |
|---|---|---|---|
| AH — atención hospitalaria | [`AH/dataset_AH.csv`](https://raw.githubusercontent.com/Ps7Pep/local-anonymizer/refs/heads/main/sample_data/AH/dataset_AH.csv) | 2.000 | ingreso + revaloración, con hora; episodios agudos |
| AP — atención primaria | [`AP/dataset_AP.csv`](https://raw.githubusercontent.com/Ps7Pep/local-anonymizer/refs/heads/main/sample_data/AP/dataset_AP.csv) | 2.000 | más jóvenes, mayoritariamente autónomos |
| LE — larga estancia | [`LE/dataset_LE.csv`](https://raw.githubusercontent.com/Ps7Pep/local-anonymizer/refs/heads/main/sample_data/LE/dataset_LE.csv) | 2.000 | mayores, dependientes, deterioro cognitivo frecuente |

**Modo multi-fichero:** cada línea también está repartida en 5 ficheros, uno por dominio CCI-SNS (`<línea>_D1_funcional_motor.csv` … `<línea>_D5_social_contextual.csv`, en la misma carpeta). Sube a la vez los 5 ficheros de una línea (arrastra varios ficheros, o Ctrl+clic en el selector): el resultado es idéntico al del fichero único de esa línea.

Formato: `patient_id, fecha, variable, valor` — `variable` es el nombre del catálogo y `valor` es lo que habría en el **registro de origen**, no la categoría del catálogo: el **valor crudo** siempre que lo haya (edad en años, Barthel 0–100, MMSE 0–30, Braden, GAD-7, Zarit, IMC con un decimal, UCLA-3 3–9, glucemia, ítem de vivienda de Gijón 1–5…), una **escala propia** para algunos códigos cerrados (audición, autocuidado, dolor crónico) y, si no, la etiqueta de la categoría. Datos completamente sintéticos; no incluyen información real de pacientes.

## Formato del CSV de entrada

La herramienta acepta **uno o más ficheros CSV** en formato largo (una fila por paciente-fecha-variable).

> **⚠ Una sesión = un dataset.** El modo multi-fichero es solo para un mismo dataset dividido en dominios temáticos (mismo universo de pacientes, variables clínicas distintas en cada fichero — p. ej. determinantes sociales en uno, autonomía funcional en otro). **No** es para datasets independientes como un CSV por línea asistencial (atención primaria, hospitalaria, sociosanitaria). Los datasets independientes deben anonimizarse en **sesiones separadas**; de lo contrario, la herramienta mezclará sus universos de pacientes al aplicar la k-anonimidad. El frontend te pide confirmarlo antes de procesar cuando subes más de un fichero.

Si tus datos están repartidos en ficheros temáticos relacionados, puedes subirlos todos a la vez. La herramienta los combina internamente y devuelve un CSV anonimizado por cada fichero original.

**Requisitos cuando se suben múltiples ficheros:**

- Solo se usan las **4 columnas esperadas**: `pacient`, `data`, `item`, `valor`. Cualquier otra columna se ignora y no llega a la salida; sus nombres se muestran tras la carga y constan en el informe
- Indica la **línea asistencial en el nombre del fichero** (p. ej. `dataset_AH.csv`; AH, AP o LE): las salidas conservan el nombre original y el CSV no lleva columna de línea
- Todos los ficheros deben compartir el **mismo identificador de paciente**
- Las variables **no deben repetirse** entre ficheros
- Todos los ficheros deben describir la **misma población** — si no es así (datasets independientes, líneas asistenciales distintas, cohortes distintas), procesa cada uno en una sesión separada

La aplicación detecta automáticamente las variantes del nombre de columna y las normaliza internamente. El nombre de las variables clínicas puede ser cualquiera — la app se adapta al contenido de cada fichero.

**Los nombres de columna personalizados también valen.** Si alguna de las 4 columnas no coincide con los alias anteriores, la pantalla de carga hace una **inferencia posicional** — asume que la 1ª columna es `pacient`, la 2ª `data`, la 3ª `item` y la 4ª `valor` — y muestra una previsualización con cuatro desplegables para que confirmes la asignación o elijas otra columna para cada campo antes de continuar. La carga nunca falla silenciosamente por nombres no reconocidos: o aceptas la propuesta con un clic o la corriges explícitamente.

### Ejemplo de filas

```csv
patient_id,fecha,variable,valor
AH00042,2024-03-02 09:15,Actividades básicas de la vida diaria (ABVD),75
AH00042,2024-03-02 09:15,Estado cognitivo,22
AH00042,2024-03-02 09:15,Continencia,Incontinencia ocasional urinaria
AH00042,2024-03-02 09:15,Edad,81
AH00042,2024-03-06 11:40,Actividades básicas de la vida diaria (ABVD),85
```

---

## Flujo de la aplicación

```
┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐    ┌──────────────┐
│  1. Carga    │───▶│ 2. Clasificación │───▶│ 3. Generalización│───▶│ 4. K-anon.  │
│  CSV + perfil│    │ QI / no-ID       │    │ bins / categorías│    │ + resultados│
└──────────────┘    └──────────────────┘    └──────────────────┘    └──────────────┘
```

### Fase 1 — Carga y perfilado

- Acepta codificaciones UTF-8, Latin-1, CP1252
- Detecta automáticamente el tipo de cada variable (numérica vs. categórica)
- Muestra estadísticas, distribución de valores y previsualización
- **Confirmación del mapeo de columnas**: los nombres se buscan primero en la tabla de alias. Si alguna de las 4 columnas canónicas (`pacient`, `data`, `item`, `valor`) no se detecta por el nombre, la interfaz muestra una previsualización del fichero y cuatro desplegables precargados con una propuesta basada en el orden de las columnas — confirmas o ajustas antes de continuar, de modo que la carga nunca falle silenciosamente por cabeceras desconocidas.
- **Auto-detección del formato de timestamp**: prueba ISO 8601, day-first (`DD/MM/AAAA`) y month-first (`MM/DD/AAAA`) sobre la columna `data`, escoge el formato con menos errores de parsing y muestra cinco valores de ejemplo para que puedas forzar otra opción si la interpretación no es correcta. Se admiten timestamps con hora/minuto y se conservan con resolución de minutos.
- **Comprobación de seguridad multi-fichero**: al subir más de un CSV, la interfaz muestra estadísticas por fichero (registros, pacientes únicos, variables), la proporción de pacientes comunes a todos los ficheros y la lista de variables que aparecen en más de uno. Se requiere marcar una casilla de confirmación antes de continuar — ver [Formato del CSV de entrada](#formato-del-csv-de-entrada).

### Fase 2 — Clasificación de variables

Para cada variable, el usuario indica su rol:

| Rol | Tratamiento automático |
|-----|----------------------|
| 🔑 Identificador directo (`pacient`) | HMAC-SHA256 con clave aleatoria de sesión que nunca se guarda (prefijo `H-`) |
| 📅 Fecha (`data`) | Delta entero en **minutos** desde la primera visita del paciente (preserva diferencias intra-día) |
| 🔍 Cuasi-identificador | Generalización definida por el usuario + k-anonimidad |
| ✅ No identificativo | Sin cambios |

### Fase 3 — Generalizaciones

Para cada cuasi-identificador, el usuario define cómo agrupar los valores:

- **Variables numéricas** → intervalos personalizados (ej: número de fármacos → `0-4`, `5-9`, `10+`)
- **Variables categóricas** → mapeo de valores originales a categorías más amplias

Los valores ausentes (NaN) se imputan automáticamente sobre los valores originales, antes de generalizar:
- Categóricos → `Desconocido`
- Numéricos → mediana del conjunto observado

Nada queda fuera de una generalización en silencio: los valores numéricos fuera de los puntos de corte pasan a `Fuera de rango`, los vacíos o no numéricos en un ítem con intervalos a `Desconocido`, y los recuentos (y los valores sin categoría asignada) se muestran en los resultados y en el informe.

**Edad y catálogo CCI-SNS.** Después de la anonimización, fuera de esta herramienta, cada ítem de la extracción se mapea a las categorías del catálogo CCI-SNS. Los datos de origen no tienen que coincidir con el catálogo: puntuaciones crudas, códigos propios, escalas con más o menos grados y nombres de ítem distintos son válidos. La herramienta solo garantiza una cosa: cuando generaliza la edad para la k, ninguna franja cruza un corte de la variable *Edad* (D5V14: 1, 2, 6, 12, 18, 46, 65, 75, 90 años), de modo que cada franja publicada cae en una sola categoría y el mapeo no es ambiguo. Por eso cada cuasi-identificador numérico ofrece la opción **«Franjas del catálogo CCI-SNS (Edad, D5V14)»**. Viene marcada por defecto cuando el nombre del ítem parece edad (`edad`, `edat`, `age`) y se puede desmarcar. Marcada, las franjas son fijas y no se pueden modificar (catálogo del 26-11-2026):

| Etiqueta (años cumplidos) | `0` | `1` | `2-5` | `6-11` | `12-17` | `18-45` | `46-64` | `65-74` | `75-89` | `90-130` |
|---|---|---|---|---|---|---|---|---|---|---|
| Categoría del catálogo | ninguna¹ | C03 Lactante | C04 Infancia | C05 Escolar | C06 Adolescencia | C07 Adulto joven | C08 Adulto maduro | C09 Persona mayor | C10 Edad avanzada | C11 Edad muy avanzada |

¹ Distinguir recién nacido (C01/C02) de lactante (C03) requiere la edad en días y las semanas de gestación, así que `0` queda sin categoría. `Desconocido` y `Fuera de rango` también quedan sin categoría. En un ítem alineado la edad ausente **no se imputa**, porque una mediana recibiría una categoría inventada. El backend rechaza cualquier otra configuración para un ítem alineado (ni cortes internos ni guiones que no sean ASCII). El informe incluye la tabla etiqueta → categoría con la fecha del catálogo: es la que usa el mapeo posterior.

### Fase 4 — K-anonimidad y resultados

- **Simulación previa**: muestra el impacto de k=2, 3, 4, 5 antes de ejecutar
- **Parámetro k**: cada combinación de cuasi-identificadores debe tener ≥ k pacientes
- **Firma longitudinal**: la combinación de un paciente es el conjunto de todos los valores que toma cada cuasi-identificador a lo largo de sus visitas (p. ej. franja de edad `18-45 | 46-64`), de modo que k se cumple también cuando un cuasi-identificador cambia entre visitas
- **Suprimir el valor antes que el paciente** (opción por ítem, activada por defecto en los ítems alineados con el catálogo): si un paciente queda en un grupo de menos de k, primero se cambian sus valores de esos ítems por `Desconocido` y se vuelve a comprobar k. Nunca se unen categorías, así que todo valor publicado se puede seguir mapeando (el valor suprimido simplemente queda sin categoría). Los pacientes que ya cumplían k no se tocan
- **Supresión**: los pacientes que siguen en grupos por debajo de k se eliminan del dataset final
- **Métricas**: flujo de pacientes, distribución de clases de equivalencia, grupos suprimidos

---

## Garantías de seguridad

La protección que ofrece este proceso se sustenta en **tres capas independientes y complementarias**:

### Capa 1 — Técnica (transformaciones aplicadas)

| Transformación | Protección |
|---------------|------------|
| HMAC-SHA256 del identificador (clave secreta de sesión, descartada) | Seudonimización no reversible por ataque de diccionario |
| Timestamp → delta entero en minutos (por paciente) | Fechas absolutas destruidas; patrones intra-día preservados |
| Generalización de cuasi-IDs | Granularidad de cruce eliminada |
| K-anonimidad | Ningún perfil de cuasi-identificadores compartido por menos de k pacientes |

### Capa 2 — Estadística (incertidumbre de presencia)

Cada dataset corresponde a una extracción acotada: una línea asistencial y, en las nuevas extracciones, el año 2024. Cuando la extracción es una **muestra** de la población de referencia, un potencial atacante no puede saber a priori si una persona concreta está en el dataset, un factor mitigador del riesgo de reidentificación reconocido por la ENISA y el Grupo de Trabajo del Artículo 29. Si la extracción incluye a toda la población de la línea y del período, esta incertidumbre no se aplica y la protección descansa en las capas 1 y 3.

### Capa 3 — Organizacional (entorno del proyecto)

- **Participantes acreditados**: acceso solo tras firmar el Acuerdo de uso de datos y confidencialidad de la fase post-Datathon InCa y de los pilotos TSI, como máximo hasta el 31 de mayo de 2027
- **Finalidad limitada**: revisión y armonización de variables, ponderación y desarrollo, evaluación y validación de modelos sobre complejidad y necesidades de cuidados
- **Prohibición de reidentificación y de cruces**: se prohíbe cualquier intento de reidentificación y la combinación con fuentes externas
- **Entorno seguro**: se trabaja en el SharePoint del proyecto y en aplicaciones publicadas en Red SARA (ISCIII); descargas solo cuando sea imprescindible, en equipos corporativos, nunca en dispositivos personales, servicios en la nube o herramientas externas, incluida la IA generativa

> La valoración final del riesgo residual corresponde al Delegado/a de Protección de Datos de cada centro.

---

## Cuasi-identificadores recomendados

| Variable | Riesgo | Recomendación |
|----------|--------|---------------|
| `edad` | 🔴 Alto | Siempre QI; franjas del catálogo CCI-SNS (fijas) y supresión del valor antes que el paciente |
| `sexo_y_o_genero` | 🔴 Alto | Siempre QI |
| `nivel_educativo` | 🟡 Medio | QI si el dataset tiene <500 pacientes |
| `situacion_de_convivencia` | 🟡 Medio | QI si el dataset tiene <500 pacientes |
| `origen` | 🟡 Medio | QI en poblaciones locales pequeñas |
| `estado_cognitivo` | 🟢 Bajo | Opcional |
| Resto de variables | 🟢 Muy bajo | No identificativas, salvo texto libre, que nunca debe incluirse |

Con 2.000 pacientes de una comunidad grande, `edad` + `sexo_y_o_genero` con k=3 ofrece una protección muy robusta.

---

## Salidas generadas

| Fichero | Formato | Para quién |
|---------|---------|-----------|
| `*_anonymized.csv` | CSV | Participantes (un solo fichero subido) |
| `datasets_anonymized.zip` | ZIP | Participantes (múltiples ficheros — un CSV por fichero original) |
| `*_report.html` (single) / `anonymization_report.html` (multi) | HTML estilizado | DPD (imprimible como PDF desde el navegador) |
| `anonymization_report.json` | JSON | Auditoría y trazabilidad |

---

## Estructura del repositorio

```
local-anonymizer/
│
├── app/
│   ├── main.py                    # FastAPI: endpoints y gestión de sesiones
│   └── modules/
│       ├── anonymizer.py          # Toda la lógica de anonimización
│       ├── report_md.py           # Generación de informe Markdown (ca/es/en)
│       └── report_html.py         # Conversión Markdown → HTML estilizado
│
├── static/
│   ├── index.html                 # Interfaz wizard de 4 fases
│   ├── css/styles.css             # Estilos (dark mode clínico)
│   └── js/
│       ├── app.js                 # Lógica frontend (vanilla JS)
│       └── i18n.js                # Traducciones: catalán, castellano, inglés
│
├── docs/
│   ├── README.es.md               # Este fichero
│   └── README.ca.md               # README en catalán
│
├── sample_data/
│   └── AH/ AP/ LE/                # Un dataset sintético por línea asistencial (2.000 pacientes)
│                                  #   dataset_<línea>.csv + 5 ficheros, uno por dominio CCI-SNS
├── catalogo_cci_sns/              # Variables y categorías provisionales CCI-SNS (copia; las usa el generador)
│
├── generate_synthetic.py          # Genera el dataset sintético (perfil fijo por paciente)
├── generate_multifile_sample.py   # Lo reparte en 5 ficheros por línea, uno por dominio (partición exacta)
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md                      # README principal (inglés)
```

---

## Requisitos

- [Docker](https://docs.docker.com/get-docker/) ≥ 24.0
- [Docker Compose](https://docs.docker.com/compose/) ≥ 2.0
- Sin otras dependencias en el host

---

## Marco legal

Este proyecto ayuda a cumplir con:

- **RGPD (Reglamento UE 2016/679)** — Art. 89 y Considerando 26 sobre tratamiento para investigación
- **LOPDGDD (LO 3/2018)** — Transposición española del RGPD
- **Dictamen 05/2014 del Grupo de Trabajo del Art. 29** — k-anonimidad como técnica reconocida
- **Guías ENISA** sobre anonimización de datos sanitarios

> ⚠️ Esta herramienta facilita el proceso técnico, pero la responsabilidad de la clasificación de variables y la validación del informe recae en el Delegado de Protección de Datos del centro.

---

## Licencia

MIT — Libre para uso, modificación y distribución. Se agradece la atribución.

---

*Construido para centros sanitarios que comparten datos clínicos para investigación protegiendo la privacidad de sus pacientes.*
