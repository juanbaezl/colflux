---
tipo: indice
---
# Directorio

Cada persona tiene su propia nota en esta carpeta. Para agregar a alguien, crea una nota con el frontmatter `tipo: persona` y los campos `rol`, `frente`, `organizacion` y `correo`.

```dataview
TABLE rol AS "Rol", frente AS "Frente", correo AS "Correo"
FROM "Personas"
WHERE tipo = "persona"
SORT frente ASC, file.name ASC
```
