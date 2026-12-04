---
tipo: indice
---
# Informes mensuales

Aquí se arma el trabajo de cada mes, de forma que el informe de actividades salga casi solo. El proceso de pago y las fechas están en [[Proceso mensual de pago]], y el formato oficial en [[Formatos e informes]].

## Cómo está organizada la carpeta

```
Informes/
└── AAAA-MM Mes/                  ← una carpeta por mes (el número delante ordena bien los años)
    ├── Informe.md                ← el informe del mes, listo para convertir a Word
    ├── Cierre del mes.md         ← lista de lo que hay que entregar y cuándo
    └── Actividades/
        └── NN Nombre/            ← una carpeta por actividad o frente de trabajo
            ├── Nombre.md         ← ficha: objetivo, avance, evidencias, obligaciones que cubre
            └── (enlace)          ← los entregables HTML viven en Equipo IA/Documentos/; cada uno puede ser un anexo del informe
```

## Reglas

- **`Informe.md` no lleva wikilinks ni marcas de Obsidian en el cuerpo**, para que se convierta limpio a Word. Lo que es solo para mí va en el frontmatter o en `Cierre del mes.md`.
- Cada fila del informe es una **obligación del contrato** ([[Actividades y entregables]]). Las fichas de actividad dicen a qué obligaciones aportan, y de ahí sale el texto de cada fila.
- **Los anexos** se entregan en PDF, con un nombre de **máximo 20 caracteres** y **sin enlaces externos**. Los entregables HTML siguen la estructura del anexo oficial (actividad, introducción, metodología, resultados, conclusiones y fuentes), así que basta con imprimirlos a PDF desde el navegador.
- **Conversión a Word:** con pandoc (`pandoc Informe.md -o Informe.docx`) y después se pasa al modelo oficial "Informe para equipo técnico". Pandoc 3.14 está instalado desde el 2 de diciembre de 2026. Si la terminal no lo encuentra, hay que abrir una nueva para que tome el PATH.

## Meses

| Mes | Informe | Cierre |
| --- | --- | --- |
| Diciembre de 2026 | [[2026-12 Diciembre/Informe\|Informe]] | [[2026-12 Diciembre/Cierre del mes\|Cierre del mes]] |
