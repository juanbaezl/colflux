---
tipo: guia
---
# Flujo de trabajo con Persephone

Cómo se desarrolla COLFLUX con Persephone (los agentes que planean, construyen y revisan) y cómo se alimenta esta base de conocimiento. La configuración se hizo el 9 de diciembre de 2026.

## Proyectos

Todo vive en la máquina de Persephone, en `Documentos/Colflux/`. Cada carpeta es un proyecto de Persephone:

| Proyecto | Repositorio | Tipo | Flujo por defecto |
| --- | --- | --- | --- |
| backend | `colflux/backend` (público) | Código COLFLUX | COLFLUX servidor |
| ia-functions | `colflux/ia-functions` (público) | Código COLFLUX | COLFLUX servidor |
| frontend | `colflux/frontend` (público) | Código COLFLUX | COLFLUX web |
| colflux-ia | `juanbaezl/colflux-ia` (compartido con [[William Herrera]]) | Vault de Obsidian | Notas |
| colflux | `juanbaezl/colflux` (este vault, privado) | Vault de Obsidian | Notas |

En esa máquina, `colflux-ia` está al lado de este vault y no dentro de `Equipo IA/`, porque Persephone no acepta un proyecto dentro de otro. Es el mismo repositorio, así que en Obsidian no cambia nada.

## Cómo se trabaja

1. **Pedir el cambio.** En el chat del planeador de backend o de ia-functions se describe lo que se quiere. El planeador lee primero la base de conocimiento (el CLAUDE.md, el grafo de Graphify de `colflux-ia` y las notas de Objetivo 2) y arma el plan.
2. **Construir y revisar.** Los agentes construyen en una rama propia del plan. Los revisores corren los chequeos y revisan la seguridad. Los agentes de código leen los vaults, pero nunca escriben en ellos.
3. **Documentar al cerrar.** Cuando el plan se completa, su planeador da dos mensajes listos para pegar:
   - en el planeador de **colflux-ia**: qué se hizo y cómo creció el proyecto, para William, en tercera persona;
   - en el planeador de **colflux**: lo que hice, para la bitácora y los informes del mes.

   Cada uno arma un plan del flujo **Notas**. El **Documentador** escribe siguiendo el CLAUDE.md del vault y, en `colflux-ia`, actualiza el grafo con `graphify update .`.
4. **Visto bueno.** Las notas quedan en la rama del plan, sin subir. Se revisan en la oficina de Persephone y se suben solo cuando se pide. En `colflux-ia`, antes de subir se trae lo que escribió William.

Para cambios que tocan backend e IA a la vez se usa **Integraciones** en Persephone. El Coordinador arma un plan conjunto con el acuerdo entre los dos y una prueba final.

## Agentes de COLFLUX

- **Backend COLFLUX**, **IA COLFLUX** y **Frontend COLFLUX** construyen.
- **Revisor de CI COLFLUX** y **Revisor de seguridad COLFLUX** revisan, junto con los revisores de UX y E2E en el frontend.
- **Documentador** escribe en los vaults.

Todos saben que:

- los repositorios de código son públicos;
- fusionar a `main` despliega a producción;
- nunca hacen commit, push ni pull request por su cuenta;
- los hallazgos de seguridad se cuentan solo en privado, nunca en commits, pull requests ni issues.

## Reglas que no cambian

- Las reglas de este vault y las de `colflux-ia` están en sus CLAUDE.md, y el Documentador las sigue.
- La pasada semántica de Graphify nunca la hace un agente de Persephone, porque mandaría las notas a terceros.
- Nada personal va a `colflux-ia`.
