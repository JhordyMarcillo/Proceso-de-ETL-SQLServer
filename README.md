# Proceso ETL - Datos MIES (Ministerio de Inclusión Económica y Social)

## 📋 Descripción del Proyecto

Este proyecto implementa un proceso ETL (Extract, Transform, Load) completo para el procesamiento de datos del Ministerio de Inclusión Económica y Social (MIES) del Ecuador. El objetivo principal es integrar, transformar y cargar datos de programas sociales (Bonos, Pensiones, Crédito de Desarrollo Humano) en un Data Warehouse diseñado para análisis y toma de decisiones.

### Tecnologías Utilizadas

| Tecnología | Propósito |
|------------|-----------|
| **SQL Server** | Base de datos relacional y Data Warehouse |
| **RapidMiner** | Herramienta ETL para extracción, transformación y carga de datos |
| **PowerDesigner** | Modelado conceptual y lógico del Data Warehouse |
| **Excel/CSV/SPSS** | Fuentes de datos origen |

---

## 📁 Estructura del Proyecto

```
Proceso-de-ETL-SQLServer/
├── README.md                          # Documentación principal
├── DWH_Bono_Conceptual.cdb           # Modelo conceptual del DWH (PowerDesigner)
├── MarcilloJhordy_Examen.docx        # Documentación del examen
├── MarcilloJhordy_Examen.pdf         # Documentación del examen (PDF)
└── 2024_BASES_ASEGURAMIENTO_NO_CONTRIBUTIVO_DICIEMBRE_EXTERNO/
    └── EXTERNO/
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_1.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_2.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_3.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_4.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_5.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_6.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_7.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_8.xlsx
        ├── BONOS Y PENSIONES_ DICIEMBRE2024_ZONA_9.xlsx
        ├── BONOS_PENSIONES_NACIONAL_DICIEMBRE2024_CSV.csv
        ├── BONOS_PENSIONES_NACIONAL_DICIEMBRE2024_SPSS.sav
        ├── CREDITO DE DESARROLLO HUMANO ACTIVOS DICIEMBRE 2024.xlsx
        ├── CREDITO DE DESARROLLO HUMANO MES DICIEMBRE 2024.xlsx
        └── Diccionario de Variables de Bonos y Pensiones.xlsx
```

---

## 🏗️ Arquitectura del Data Warehouse

### Modelo Conceptual (DWH_Bono_Conceptual.cdb)

El Data Warehouse está diseñado con una arquitectura **Estrella (Star Schema)** con las siguientes dimensiones y tabla de hechos:

```
                    ┌─────────────────────┐
                    │   FAC_TRANSACCION   │
                    │  (Tabla de Hechos)  │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ DIM_UBICACION   │  │  DIM_BONO       │  │DIM_BENEFICIARIO │
│ - DUBI_ID (PK)  │  │  - DBON_ID (PK) │  │ - DBEN_ID (PK)  │
│ - DUBI_Zona     │  │  - DBON_Tipo    │  │ - DBEN_Genero   │
│ - DUBI_Provincia│  │    Subsidio     │  │ - DBEN_Edad     │
│ - DUBI_Canton   │  │  - DBON_Tipo    │  │ - DBEN_Etnia    │
│ - DUBI_Parroquia│  │    Credito      │  │ - DBEN_Nivel    │
│ - DUBI_TipoZona │  └─────────────────┘  │    Instruccion  │
└─────────────────┘                       └─────────────────┘
          │
          │                    ┌─────────────────┐
          └───────────────────▶│  DIM_ACTIVIDAD  │
                               │  - DACT_ID (PK) │
                               │  - DACT_Actividad│
                               │  - DACT_Tipo     │
                               │    Actividad    │
                               └─────────────────┘
          ┌────────────────────┐
          │    DIM_CREDITO     │
          │  - DCRE_ID (PK)    │
          │  - DCRE_TipoCredito│
          │  - DCRE_Fecha      │
          │    PrimeraCuota    │
          │  - DCRE_Cuotas     │
          │    Canceladas      │
          │  - DCRE_Numero     │
          │    Cuotas          │
          └────────────────────┘
```

---

## 📊 Descripción de las Dimensiones

### 1. DIM_UBICACION (Dimensión de Ubicación Geográfica)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| DUBI_ID | INT (PK) | Identificador único de la ubicación |
| DUBI_Zona | VARCHAR(100) | Zona geográfica (1-9) |
| DUBI_Provincia | VARCHAR(100) | Provincia del Ecuador |
| DUBI_Canton | VARCHAR(100) | Cantón |
| DUBI_Parroquia | VARCHAR(100) | Parroquia |
| DUBI_TipoZona | VARCHAR(1024) | Clasificación de la zona (Urbana/Rural) |
| DUBI_FechaCarga | DATE | Fecha de carga de datos |

### 2. DIM_BONO (Dimensión de Bonos y Subsidios)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| DBON_ID | INT (PK) | Identificador único del bono |
| DBON_TipoSubsidio | VARCHAR(255) | Tipo de subsidio (Bono de Desarrollo Humano, etc.) |
| DBON_TipoCredito | VARCHAR(255) | Tipo de crédito asociado |
| DBON_FechaCarga | DATE | Fecha de carga de datos |

### 3. DIM_BENEFICIARIO (Dimensión de Beneficiarios)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| DBEN_ID | INT (PK) | Identificador único del beneficiario |
| DBEN_Genero | VARCHAR(255) | Género del beneficiario |
| DBEN_Edad | INT | Edad del beneficiario |
| DBEN_Etnia | VARCHAR(255) | Etnia del beneficiario |
| DBEN_NivelInstruccion | VARCHAR(255) | Nivel de instrucción educativa |
| DBEN_FechaCarga | DATE | Fecha de carga de datos |

### 4. DIM_ACTIVIDAD (Dimensión de Actividades)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| DACT_ID | INT (PK) | Identificador único de la actividad |
| DACT_Actividad | VARCHAR(255) | Descripción de la actividad |
| DACT_TipoActividad | VARCHAR(255) | Tipo de actividad |
| DACT_FechaCarga | DATE | Fecha de carga de datos |

### 5. DIM_CREDITO (Dimensión de Crédito de Desarrollo Humano)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| DCRE_ID | INT (PK) | Identificador único del crédito |
| DCRE_TipoCredito | VARCHAR(255) | Tipo de crédito |
| DCRE_FechaPrimeraCuota | DATETIME | Fecha de la primera cuota |
| DCRE_CuotasCanceladas | INT | Número de cuotas canceladas |
| DCRE_NumeroCuotas | INT | Total de cuotas del crédito |
| DCRE_FechaCarga | DATE | Fecha de carga de datos |

### 6. FAC_TRANSACCION (Tabla de Hechos)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| FTRA_FechaCarga | DATE | Fecha de carga de la transacción |
| FK_DUBI_ID | INT (FK) | Clave foránea a DIM_UBICACION |
| FK_DBON_ID | INT (FK) | Clave foránea a DIM_BONO |
| FK_DBEN_ID | INT (FK) | Clave foránea a DIM_BENEFICIARIO |
| FK_DACT_ID | INT (FK) | Clave foránea a DIM_ACTIVIDAD |
| FK_DCRE_ID | INT (FK) | Clave foránea a DIM_CREDITO |

---

## 🔄 Proceso ETL con RapidMiner

### 1. EXTRACT (Extracción)

#### Fuentes de Datos

| Fuente | Formato | Descripción |
|--------|---------|-------------|
| Bonos y Pensiones Zona 1-9 | Excel (.xlsx) | Datos desagregados por zona geográfica |
| Bonos y Pensiones Nacional | CSV | Datos consolidados a nivel nacional |
| Bonos y Pensiones Nacional | SPSS (.sav) | Datos en formato estadístico SPSS |
| CDH Activos | Excel (.xlsx) | Crédito de Desarrollo Humano activos |
| CDH Mes | Excel (.xlsx) | Crédito de Desarrollo Humano del mes |

#### Conexiones en RapidMiner

```rapidminer
# Conexión a Fuentes de Datos
├── Excel Read (Zona 1)
├── Excel Read (Zona 2)
├── Excel Read (Zona 3)
├── Excel Read (Zona 4)
├── Excel Read (Zona 5)
├── Excel Read (Zona 6)
├── Excel Read (Zona 7)
├── Excel Read (Zona 8)
├── Excel Read (Zona 9)
├── CSV Read (Nacional)
├── SPSS Read (Nacional)
├── Excel Read (CDH Activos)
└── Excel Read (CDH Mes)
```

### 2. TRANSFORM (Transformación)

#### Operaciones de Transformación

```rapidminer
# Procesos de Transformación
├── Unión de Datos
│   └── Append (Combinar zonas 1-9 con datos nacionales)
│
├── Limpieza de Datos
│   ├── Remove Duplicates (Eliminar duplicados)
│   ├── Replace Missing Values (Tratar valores nulos)
│   └── Trim Strings (Eliminar espacios en blanco)
│
├── Normalización
│   ├── Normalize (Estandarizar formatos de fecha)
│   ├── Map Clustering (Categorizar edades)
│   └── Rename (Estandarizar nombres de columnas)
│
├── Enriquecimiento
│   ├── Generate Attributes (Crear campos calculados)
│   ├── Join (Vincular con diccionario de variables)
│   └── Filter Examples (Filtrar registros válidos)
│
└── Preparación para Carga
    ├── Sort (Ordenar por ключевые campos)
    └── Set Role (Definir roles de atributos)
```

#### Reglas de Transformación Específicas

##### Normalización de Géneros
```sql
-- Mapeo de géneros a valores estándar
MASCULINO, M, HOMBRE  -> 'MASCULINO'
FEMENINO, F, MUJER    -> 'FEMENINO'
```

##### Categorización de Edades
```sql
-- Creación de rangos etarios
NIÑO:      0-12 años
ADOLESCENTE: 13-17 años
JOVEN:     18-29 años
ADULTO:    30-59 años
ADULTO_MAYOR: 60+ años
```

##### Estandarización de Fechas
```sql
-- Conversión a formato estándar YYYY-MM-DD
'DD/MM/YYYY' -> 'YYYY-MM-DD'
'MM/DD/YYYY' -> 'YYYY-MM-DD'
```

### 3. LOAD (Carga)

#### Carga a SQL Server

```rapidminer
# Procesos de Carga
├── Write Database (SQL Server)
│   ├── Carga DIM_UBICACION
│   ├── Carga DIM_BONO
│   ├── Carga DIM_BENEFICIARIO
│   ├── Carga DIM_ACTIVIDAD
│   ├── Carga DIM_CREDITO
│   └── Carga FAC_TRANSACCION
│
├── Índices
│   ├── Create Primary Keys
│   ├── Create Foreign Keys
│   └── Create Non-Clustered Indexes
│
└── Validación
    ├── Count Verification
    └── Data Quality Check
```

#### Script SQL de Creación de Tablas

```sql
-- Dimensión UBICACION
CREATE TABLE DIM_UBICACION (
    DUBI_ID INT PRIMARY KEY,
    DUBI_Zona VARCHAR(100),
    DUBI_Provincia VARCHAR(100),
    DUBI_Canton VARCHAR(100),
    DUBI_Parroquia VARCHAR(100),
    DUBI_TipoZona VARCHAR(1024),
    DUBI_FechaCarga DATE
);

-- Dimensión BONO
CREATE TABLE DIM_BONO (
    DBON_ID INT PRIMARY KEY,
    DBON_TipoSubsidio VARCHAR(255),
    DBON_TipoCredito VARCHAR(255),
    DBON_FechaCarga DATE
);

-- Dimensión BENEFICIARIO
CREATE TABLE DIM_BENEFICIARIO (
    DBEN_ID INT PRIMARY KEY,
    DBEN_Genero VARCHAR(255),
    DBEN_Edad INT,
    DBEN_Etnia VARCHAR(255),
    DBEN_NivelInstruccion VARCHAR(255),
    DBEN_FechaCarga DATE
);

-- Dimensión ACTIVIDAD
CREATE TABLE DIM_ACTIVIDAD (
    DACT_ID INT PRIMARY KEY,
    DACT_Actividad VARCHAR(255),
    DACT_TipoActividad VARCHAR(255),
    DACT_FechaCarga DATE
);

-- Dimensión CREDITO
CREATE TABLE DIM_CREDITO (
    DCRE_ID INT PRIMARY KEY,
    DCRE_TipoCredito VARCHAR(255),
    DCRE_FechaPrimeraCuota DATETIME,
    DCRE_CuotasCanceladas INT,
    DCRE_NumeroCuotas INT,
    DCRE_FechaCarga DATE
);

-- Tabla de Hechos TRANSACCION
CREATE TABLE FAC_TRANSACCION (
    FTRA_ID INT PRIMARY KEY IDENTITY(1,1),
    FTRA_FechaCarga DATE,
    FK_DUBI_ID INT,
    FK_DBON_ID INT,
    FK_DBEN_ID INT,
    FK_DACT_ID INT,
    FK_DCRE_ID INT,
    FOREIGN KEY (FK_DUBI_ID) REFERENCES DIM_UBICACION(DUBI_ID),
    FOREIGN KEY (FK_DBON_ID) REFERENCES DIM_BONO(DBON_ID),
    FOREIGN KEY (FK_DBEN_ID) REFERENCES DIM_BENEFICIARIO(DBEN_ID),
    FOREIGN KEY (FK_DACT_ID) REFERENCES DIM_ACTIVIDAD(DACT_ID),
    FOREIGN KEY (FK_DCRE_ID) REFERENCES DIM_CREDITO(DCRE_ID)
);
```

---

## 📈 Métricas y KPIs

### Indicadores de Gestión

| KPI | Descripción | Fórmula |
|-----|-------------|---------|
| Total Beneficiarios | Número total de beneficiarios | COUNT(DISTINCT DBEN_ID) |
| Distribución por Género | % de beneficiarios por género | COUNT(Genero) / Total * 100 |
| Cobertura por Zona | Beneficiarios por zona geográfica | GROUP BY DUBI_Zona |
| Tipo de Subsidio | Distribución de tipos de bono | GROUP BY DBON_TipoSubsidio |
| Indicador de Morosidad | % de cuotas canceladas | DCRE_CuotasCanceladas / DCRE_NumeroCuotas |

---

## 🔧 Requisitos del Sistema

### Software Requerido

| Componente | Versión Mínima | Descripción |
|------------|-----------------|-------------|
| SQL Server | 2019 o superior | Motor de base de datos |
| RapidMiner | Studio 9.x o superior | Herramienta ETL |
| Microsoft Office | 2016 o superior | Para archivos Excel |
| IBM SPSS Statistics | 20 o superior | Para archivos .sav (opcional) |
| PowerDesigner | 16.5 o superior | Para modelado (opcional) |

### Hardware Recomendado

| Recurso | Mínimo | Recomendado |
|---------|--------|-------------|
| RAM | 8 GB | 16 GB |
| Disco | 50 GB | 100 GB SSD |
| Procesador | Dual Core | Quad Core |

---

## 🚀 Guía de Instalación y Ejecución

### Paso 1: Preparar el Entorno

1. Instalar SQL Server con autenticación Windows/SQL
2. Crear la base de datos del Data Warehouse:
```sql
CREATE DATABASE DWH_MIES;
GO
```

3. Ejecutar el script de creación de tablas

### Paso 2: Configurar RapidMiner

1. Abrir RapidMiner Studio
2. Importar los procesos ETL (.rmp files)
3. Configurar las conexiones a Excel/CSV/SPSS
4. Configurar la conexión a SQL Server

### Paso 3: Ejecutar el Proceso ETL

1. Ejecutar el proceso de Extracción
2. Validar los datos extraídos
3. Ejecutar el proceso de Transformación
4. Validar las transformaciones
5. Ejecutar el proceso de Carga
6. Validar los datos cargados

---

## 📝 Dictionary de Variables

Para una descripción detallada de las variables, consultar el archivo:
- `Diccionario de Variables de Bonos y Pensiones.xlsx`

---

## 🛡️ Consideraciones de Calidad de Datos

### Reglas de Validación

| Regla | Descripción | Acción en Error |
|-------|-------------|-----------------|
| Integridad Referencial | Las claves foráneas deben existir | Rechazar registro |
| Validación de Fechas | Fechas en formato válido | Convertir/Nulo |
| Rangos de Edad | Edad entre 0 y 120 | Ajustar/Nulo |
| Valores Nulos Requeridos | Campos obligatorios no nulos | Rechazar registro |
| Duplicados | Registros duplicados | Consolidar/Eliminar |

---

## 📊 Carga de Datos Estimada

| Fuente | Registros Aproximados | Frecuencia |
|--------|----------------------|------------|
| Bonos Zonas 1-9 | ~500,000 | Mensual |
| Nacional CSV | ~1,000,000 | Mensual |
| Nacional SPSS | ~1,000,000 | Mensual |
| CDH Activos | ~200,000 | Mensual |
| CDH Mes | ~50,000 | Mensual |

---

## 👥 Autores y Contribuidores

- **Mateo** - Creador del modelo conceptual
- **rquis** - Desarrollo ETL y modelado dimensional

---



## 📚 Referencias

- Ministerio de Inclusión Económica y Social (MIES) - www.mies.gob.ec
- Documentación de RapidMiner - docs.rapidminer.com
- Documentación de SQL Server - docs.microsoft.com

---

## 📅 Historial de Versiones

| Versión | Fecha | Descripción |
|---------|-------|-------------|
| 1.0 | 2025-05-XX | Versión inicial del proyecto ETL |

---

## 📝 Licencia

Este proyecto está protegido bajo una licencia propietaria.
El uso, modificación o redistribución requiere autorización expresa del autor.

