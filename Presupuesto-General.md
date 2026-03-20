Diagrama Entidad-Relación (Flujo Financiero)
El siguiente diagrama muestra la arquitectura unificada de los módulos conectados hacia la bolsa central de presupuesto. (Nota: Por claridad visual, se han omitido los campos estándar de auditoría en este gráfico).

```mermaid
erDiagram
    %% ==========================================
    %% CORE Y MAESTROS
    %% ==========================================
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
        numeric apropiacion_inicial
        numeric presupuesto_vigente
        int id_vigencia FK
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
´´´