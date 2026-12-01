# AgendaCore LPS — Proyecto Integrador (SaaS Multi-Tenant)

Diseño de una **Línea de Productos de Software (LPS)** para la gestión de citas, reservas, recordatorios y cobros en modalidad **SaaS multi-tenant**, validada en **FeatureIDE / FlamapyIDE**, documentada con arquitectura **C4 Nivel 2** y evaluada económicamente con el modelo **SIMPLE** de Clements & Northrop (2002).

## Estructura del Repositorio

```text
├── feature-model/
│   ├── agendacore.xml           # Modelo de características en formato FeatureIDE (.xml)
│   └── agendacore_foda.png      # Diagrama FODA completo con restricciones cross-tree
├── architecture/
│   ├── agendacore_c4_l2.png     # Diagrama C4 Nivel 2 (Monolito Modular: SPA + API + BD)
│   └── agendacore_c4_l2.svg     # Versión vectorial del diagrama C4 Nivel 2
├── configs/
│   ├── product1_clinic.config   # Producto 1: AgendaCore Clinic (Clínicas y consultorios)
│   ├── product2_salon.config    # Producto 2: AgendaCore Salon (Salones de belleza y barberías)
│   └── product3_fit.config      # Producto 3: AgendaCore Fit (Gimnasios y clases grupales)
└── docs/
    └── informe.pdf              # Informe técnico final del proyecto (12 páginas)
```

## Resumen del Modelo y Métricas

- **Dominio:** Plataforma SaaS multi-tenant (aislamiento lógico por `tenant_id` en base de datos relacional).
- **Portafolio (4 productos):** *AgendaCore Clinic*, *AgendaCore Salon*, *AgendaCore Fit* y *AgendaCore Gastro*.
- **Modelo FODA:** **35 nodos totales** (`1` raíz, `7` grupos organizadores, **27 características concretas**), con **8 características comunes obligatorias**, **6 puntos de variación (`VP1`–`VP6`)** y **6 restricciones (*Cross-Tree Constraints*, `CTC-1`–`CTC-6`)**.
- **Validación formal (FeatureIDE / FlamapyIDE):**
  - Modelo satisfacible: **Sí** (`0` *dead features*, `0` *false optional*).
  - Combinaciones sin restricciones: **73,728**
  - Configuraciones válidas con `CTC-1`–`CTC-6`: **11,664**
- **Arquitectura:** Monolito modular de **3 contenedores** (`Frontend Web SPA`, `Backend API Modular`, `Base de Datos Relacional`) + `Servidor SMTP`.
- **Análisis ROI (SIMPLE — Clements & Northrop, 2002):**
  - Inversión inicial ($C_{org}+C_{cab}$): **$18,600 USD** ($C_{org}=\$1,800 + C_{cab}=\$16,800$).
  - Ahorro unitario por producto: **$7,800 USD** ($C_{prod}=\$12,000$ vs. $C_{var}=\$4,200$).
  - **Punto de equilibrio:** **$n^* = 2.38$ productos** (rentable desde el 3.er producto; ahorro neto de **+$12,600 USD** al completar 4 productos).
