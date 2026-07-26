# Panel de Riesgo y Monitoreo — Precio del WTI

Dashboard interactivo en Quarto: precio del WTI, inventarios de crudo,
índice del dólar y riesgo geopolítico (GPR), 2022–2026.

## Archivos

```
dashboard_wti_final/
├── README.md                    <- este archivo
├── dashboard_final.qmd          <- código fuente del dashboard
└── dataset_dashboard_wti.csv    <- datos ya consolidados (reales)
```

## Requisitos

- Python 3.10+
- [Quarto CLI](https://quarto.org/docs/get-started/)
- Paquetes de Python:
  ```
  pip install pandas plotly jupyter ipykernel
  ```

## Cómo renderizarlo

Con los 3 archivos en la misma carpeta:

```
quarto render dashboard_final.qmd
```

Esto genera `dashboard_final.html` — ábrelo con doble clic para verlo en
el navegador. Es completamente autocontenido (no necesita internet ni
archivos externos para visualizarse una vez generado).

En VS Code, con la extensión de Quarto instalada, también puedes usar
`Ctrl+Shift+K` con el `.qmd` abierto, en vez del comando de arriba.

## Reproducibilidad

`dataset_dashboard_wti.csv` es un dato ya consolidado (no se regenera
aquí) — así que este mini-proyecto es reproducible en el sentido de
"cualquiera con estos 3 archivos obtiene exactamente el mismo dashboard",
sin depender de descargas externas, rutas absolutas, ni pasos manuales.
