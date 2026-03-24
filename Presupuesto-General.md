Diagrama Entidad-Relación (Flujo Financiero)
El siguiente diagrama muestra la arquitectura unificada de los módulos conectados hacia la bolsa central de presupuesto. (Nota: Por claridad visual, se han omitido los campos estándar de auditoría en este gráfico).

```mermaid
erDiagram
    %% ==========================================
    %% CORE Y MAESTROS
    %% ==========================================
    estado_documento {
        int id_estado PK
        varchar nombre_estado UK
        varchar descripcion
    }

    vigencia {
        int id_vigencia PK
        int anio_vigencia
        date fecha_inicio
        date fecha_fin
        varchar estado_vigencia
    }

    unidad_ejecutora {
        int id_unidad PK
        varchar codigo_unidad UK
        varchar nombre_unidad
    }

    catalogo_jerarquico {
        int id_catalogo PK
        varchar codigo_catalogo UK
        varchar nombre_rubro
        int id_padre FK
    }

    rubro_presupuestal {
        int id_rubro PK
        varchar codigo_catalogo FK
        varchar componente_presupuesto
        varchar tipo_rubro
        varchar codigo_unidad_ejecutora FK
    }

    presupuesto {
        int id_presupuesto PK
        varchar codigo_presupuestal UK "PUENTE DE ORO"
        decimal apropiacion_inicial
        decimal presupuesto_vigente
        int id_vigencia FK
        int id_estado FK
    }

    tipo_centro_costo {
        int id_tipo PK
        varchar nombre
    }

    centro_costo {
        int id_centro_costo PK
        int id_tipo FK
        varchar nombre
        varchar codigo_proyecto
    }

    municipio {
        varchar id_municipio PK
        varchar nombre_municipio
    }

    %% ==========================================
    %% MÓDULO 1: NÓMINA
    %% ==========================================
    concepto_nomina {
        varchar id_concepto PK
        varchar codigo_imputacion
        varchar nombre
    }

    presupuesto_nomina {
        int id_presupuesto_nomina PK
        int id_centro_costo FK
        varchar id_concepto FK
        int id_vigencia FK
        decimal valor_apropiado
    }

    presupuesto_planeacion {
        varchar id_concepto FK
        varchar codigo_presupuestal FK "Consumo de bolsa"
    }

    %% ==========================================
    %% MÓDULO 2: MATRÍCULAS
    %% ==========================================
    ingresos_matricula {
        varchar id_ingreso_matricula PK
        varchar id_municipio FK
        int id_vigencia FK
        int id_centro_costo FK
        varchar codigo_presupuestal FK "Alimento de bolsa"
        decimal descuento
        int numero_estudiantes
    }

    %% ==========================================
    %% MÓDULO 3: PROYECTOS ESPECIALES
    %% ==========================================
    proyecto_especial {
        int id_proyecto_especial PK
        varchar nombre
        varchar codigo_proyecto
    }

    presupuesto_proyecto_especial {
        varchar id PK
        int id_vigencia FK
        int id_proyecto_especial FK
        varchar codigo_dane UK
        decimal valor
    }

    proyecto_especial_catalogo {
        int id PK
        varchar codigo_dane FK
        varchar codigo_presupuestal FK "Consumo/Alimento"
    }

    %% ==========================================
    %% RELACIONES (Líneas del diagrama)
    %% ==========================================
    
    %% Relaciones Core
    catalogo_jerarquico ||--o{ catalogo_jerarquico : "padre_de"
    catalogo_jerarquico ||--o{ rubro_presupuestal : "define"
    unidad_ejecutora ||--o{ rubro_presupuestal : "ejecuta"
    rubro_presupuestal ||--o{ presupuesto : "asigna_a"
    vigencia ||--o{ presupuesto : "periodo_de"
    estado_documento ||--o{ presupuesto : "regula_estado"

    %% Relaciones Maestros
    tipo_centro_costo ||--o{ centro_costo : "clasifica"

    %% Relaciones Nómina
    centro_costo ||--o{ presupuesto_nomina : "gasta_en"
    concepto_nomina ||--o{ presupuesto_nomina : "detalla"
    vigencia ||--o{ presupuesto_nomina : "periodo_de"
    concepto_nomina ||--o{ presupuesto_planeacion : "planea"

    %% Relaciones Matrículas
    municipio ||--o{ ingresos_matricula : "sede_de"
    vigencia ||--o{ ingresos_matricula : "periodo_de"
    centro_costo ||--o{ ingresos_matricula : "recauda_en"

    %% Relaciones Proyectos Especiales
    vigencia ||--o{ presupuesto_proyecto_especial : "periodo_de"
    proyecto_especial ||--o{ presupuesto_proyecto_especial : "financia"
    presupuesto_proyecto_especial ||--o{ proyecto_especial_catalogo : "cruza_dane"

    %% LOS PUENTES DE ORO (Hacia el presupuesto central)
    presupuesto ||--o{ presupuesto_planeacion : "afecta (Nómina)"
    presupuesto ||--o{ ingresos_matricula : "afecta (Matrículas)"
    presupuesto ||--o{ proyecto_especial_catalogo : "afecta (Proyectos)"
```
---

# Sistema Financiero Integrado

## Universidad de Caldas

---

## Descripción

Este sistema modela la gestión financiera institucional integrando:

* Presupuesto general
* Nómina (gastos)
* Matrículas (ingresos)
* Proyectos especiales

Todos los módulos se conectan mediante el **código presupuestal**, permitiendo trazabilidad completa del flujo financiero.

---

## Navegación

* [[CORE – Presupuesto]]
* [[Tablas Maestras]]
* [[Módulo Nómina]]
* [[Módulo Matrículas]]
* [[Módulo Proyectos]]
* [[Relaciones del Modelo]]

---

## Arquitectura

El sistema sigue una arquitectura modular:

* CORE → Control presupuestal
* Módulos → Consumo o generación de recursos
* Puentes → Integración mediante `codigo_presupuestal`

---

# CORE – Presupuesto General

---

## Tabla: vigencia

Define los periodos presupuestales.

### Campos:

* **id_vigencia**: Identificador único de la vigencia
* **anio_vigencia**: Año fiscal (ej: 2026 - 2025)
* **fecha_inicio**: Fecha de inicio del periodo
* **fecha_fin**: Fecha de finalización
* **estado_vigencia**: Estado (abierta, cerrada, en ejecución)
* **fecha_apertura**: Fecha en que se habilita el presupuesto
* **fecha_cierre**: Fecha de cierre del periodo

### Auditoría:

* **created_at**: Fecha de creación
* **updated_at**: Fecha de actualización
* **created_by**: Usuario creador
* **updated_by**: Usuario que modifica
* **is_deleted**: Eliminación lógica

---

## Tabla: unidad_ejecutora

Representa las dependencias responsables del presupuesto.

### Campos:

* **id_unidad**: Identificador único
* **codigo_unidad**: Código institucional dependiendo del departamento (ej: cod. 10 pertenece a facultad IA e ingenierias)
* **nombre_unidad**: Nombre de la unidad o departamento

---

## Tabla: catalogo_jerarquico

Estructura jerárquica de los rubros.

### Campos:

* **id_catalogo**: Identificador
* **codigo_catalogo**: Código único del rubro
* **nombre_rubro**: Nombre del rubro
* **tam_catalogo**: Nivel jerárquico
* **id_padre**: Referencia al rubro padre

---

## Tabla: rubro_presupuestal

Define los rubros presupuestales.

### Campos:

* **id_rubro**: Identificador
* **codigo_catalogo**: Relación con catálogo - codigo unico del rubro
* **componente_presupuesto**
* **tipo_rubro**: ingreso o gasto
* **codigo_unidad_ejecutora**: Responsable del rubro

---

## Tabla: presupuesto

Contiene los valores presupuestales.

### Campos:

* **id_presupuesto**: Identificador
* **codigo_presupuestal**: Código del rubro
* **apropiacion_inicial**: Valor aprobado inicialmente
* **presupuesto_vigente**: Valor actualizado
* **id_vigencia**: Relación con vigencia

---

# Tablas Maestras

---

## Tabla: tipo_centro_costo

Clasificación de centros de costo.

### Campos:

* **id_tipo**: Identificador
* **nombre**: Tipo (posgrado, pregrado, etc.)

---

## Tabla: centro_costo

Unidad donde ocurre el gasto o ingreso.

### Campos:

* **id_centro_costo**: Identificador
* **id_tipo**: Relación con tipo
* **nombre**: Nombre del centro
* **codigo_proyecto**: Código asociado / usado en matriculas

---

## Tabla: municipio

Ubicación geográfica.

### Campos:

* **id_municipio**: Código del municipio
* **nombre_municipio**: Nombre del municipio

---

# Módulo de Nómina (Gasto)

---

## Tabla: concepto_nomina

Catálogo de conceptos de nómina.

### Campos:

* **id_concepto**: Identificador único
* **codigo_imputacion**: Código presupuestal asociado (Ej: 22310010102010101
)
* **nombre**: Nombre del concepto

---

## Tabla: presupuesto_nomina

Registra los gastos de nómina.

### Campos:

* **id_presupuesto_nomina**: Identificador
* **id_centro_costo**: Unidad que ejecuta el gasto
* **id_concepto**: Tipo de gasto
* **id_vigencia**: Periodo
* **valor_apropiado**: Valor asignado
* **fecha_registro**: Fecha del registro

---

## Tabla: presupuesto_planeacion (PUENTE)

Conecta nómina con el presupuesto.

### Campos:

* **id_concepto**: Concepto de nómina
* **codigo_presupuestal**: Rubro presupuestal relacionado

---

# Módulo de Matrículas (Ingreso)

---

## Tabla: ingresos_matricula

Registra ingresos por matrículas.

### Campos:

* **id_ingreso_matricula**: Identificador
* **id_municipio**: Ubicación del estudiante
* **id_vigencia**: Periodo
* **id_centro_costo**: Programa académico
* **codigo_presupuestal**: Rubro que recibe el ingreso
* **cohorte**: Grupo académico (ej: 2025-1, 2026-2)
* **descuento**: Valor descontado
* **numero_estudiantes**: Cantidad de estudiantes

---

# Módulo de Proyectos Especiales

---

## Tabla: proyecto_especial

Define proyectos institucionales.

### Campos:

* **id_proyecto_especial**: Identificador
* **nombre**: Nombre del proyecto
* **codigo_proyecto**: Código interno
* **descripcion**: Detalle del proyecto

---

## Tabla: presupuesto_proyecto_especial

Registra valores del proyecto.

### Campos:

* **id**: Identificador
* **id_vigencia**: Periodo
* **id_proyecto_especial**: Proyecto
* **codigo_dane**: Código externo
* **descripcion_dane**: Descripción
* **valor**: Monto
* **tipo**: ingreso o gasto

---

## Tabla: proyecto_especial_catalogo (PUENTE)

Relación con el presupuesto.

### Campos:

* **id**: Identificador
* **codigo_dane**: Código del proyecto
* **codigo_presupuestal**: Rubro asociado

# Relaciones del Modelo

---

## CORE

* catalogo_jerarquico → jerarquía (self join)
* rubro_presupuestal → catalogo_jerarquico
* rubro_presupuestal → unidad_ejecutora
* presupuesto → vigencia
* presupuesto → rubro_presupuestal

---

## NÓMINA

* presupuesto_nomina → centro_costo
* presupuesto_nomina → concepto_nomina
* presupuesto_nomina → vigencia
* presupuesto_planeacion → concepto_nomina
* presupuesto_planeacion → presupuesto

---

## MATRÍCULAS

* ingresos_matricula → municipio
* ingresos_matricula → vigencia
* ingresos_matricula → centro_costo
* ingresos_matricula → presupuesto

---

## PROYECTOS

* presupuesto_proyecto_especial → vigencia
* presupuesto_proyecto_especial → proyecto_especial
* proyecto_especial_catalogo → presupuesto

---

## Integración

Todos los módulos se conectan mediante:

codigo_presupuestal

Esto permite integrar:

* Ingresos
* Gastos
* Proyectos

en un único sistema financiero.

---

