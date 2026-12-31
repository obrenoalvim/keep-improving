<div align="center">

<img src=".github/logo.svg" alt="Logo de Keep Improving" width="120" height="120">

# Keep Improving

**Un bucle autónomo de mejora para Claude Code.**<br>
Corrige bugs, escribe los tests que faltan, pule UI y UX, y deja las ideas más grandes en cola para tu revisión. Nunca hace commit.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/obrenoalvim/keep-improving?style=flat&logo=github&color=4ade80)](https://github.com/obrenoalvim/keep-improving/stargazers)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-5B5BD6)](#inicio-rápido)

[English](README.md) · [Português](README.pt.md) · **Español**

[Qué hace](#qué-hace) · [Inicio rápido](#inicio-rápido) · [El panel de revisión](#el-panel-de-revisión) · [Ejemplo](#ejemplo) · [La regla](#la-regla-que-importa) · [Instalación](#instalación) · [Preguntas frecuentes](#preguntas-frecuentes)

<img src=".github/social-preview.png" alt="keep-improving: Your product improves. You approve the commit." width="860">

</div>

---

Keep Improving es una skill de Claude Code para la mejora continua de producto. Apúntala a un proyecto y se queda en él: corrige bugs, escribe los tests que faltan, pule UI y UX, y propone funcionalidades que valga la pena construir.

## Qué hace

En cada ciclo: investiga el dominio del producto, lee el código, pasa el objetivo por un panel de revisión de diez roles, aplica lo que puede con seguridad y deja el resto en cola para tu revisión.

**Los cambios seguros se aplican de inmediato, sin commit:** un test faltante para código que ya está en producción, un bug con una causa única y clara, pulido pequeño de UI/UX, texto alternativo o aria labels faltantes, código muerto confirmado.

**Los cambios sensibles van a `TODO IMPROVEMENTS.md`** con la categoría, la fuente, los archivos exactos, el motivo y el riesgo. Funcionalidades nuevas, cambios de layout, refactors que cruzan más de un archivo, actualizaciones de dependencias: todo queda en cola y nada se aplica solo.

La skill se detiene cuando se lo pides o cuando de verdad no queda nada por mejorar. Si el contexto se acaba a mitad de un ciclo, actualiza `TODO IMPROVEMENTS.md` para que una sesión nueva retome desde ahí.

## Inicio rápido

```
/plugin marketplace add obrenoalvim/keep-improving
/plugin install keep-improving@keep-improving
```

Luego dile a Claude: "Ejecuta Keep Improving en este proyecto."

---

## El panel de revisión

Cada ciclo mira el objetivo con diez lentes, para que el código y el diseño/UX se revisen juntos y no solo el código. Cada rol hace su propia pregunta y los hallazgos entran en la misma clasificación seguro/sensible.

| Rol | Qué pregunta |
|---|---|
| **PM** | ¿Esto resuelve un problema real de un usuario real? ¿Prioridad correcta o alcance que crece? |
| **PO** | ¿El comportamiento coincide con lo que la funcionalidad debería hacer? ¿Falta un caso en el propio requisito? |
| **Dev Jr** | ¿Alguien nuevo en este archivo puede leerlo? Nombres, números mágicos, comentarios faltantes. |
| **Dev Semi Senior** | ¿Sigue los patrones de este código y los modismos del stack? |
| **Dev Sr** | ¿Qué se rompe bajo carga o con entradas raras? Condiciones de carrera, fallos silenciosos. |
| **Arquitecto de Software** | ¿Las capas y el acoplamiento están bien? ¿Esta decisión va a doler dentro de seis meses? |
| **Ingeniero de Software** | ¿Build, CI, deploy y tooling están sanos? |
| **QA** | ¿Qué tests faltan? ¿Qué podría regresar? ¿Está verificado o solo "se ve bien"? |
| **UI** | Consistencia visual, espaciado, layout responsive, accesibilidad. |
| **UX** | Fricción en el flujo, estados vacío, error y carga, textos confusos. |

Un rol sin nada que señalar lo dice. El panel decide qué mirar. Nunca crea un tercer grupo ni se salta la regla de commit.

## Ejemplo

Un hallazgo sensible llega a `TODO IMPROVEMENTS.md` con este formato (los campos los define la skill):

```markdown
### Show an empty state in the invoices table
- **Category:** UI-UX
- **Flagged by:** UX, QA
- **Source:** none
- **What:** Render a "No invoices yet" message with a create button when the list is empty.
- **Where:** `src/components/InvoiceTable.tsx`, the render branch after line 48.
- **Why:** Today the table renders a blank card, and a new user cannot tell whether loading failed.
- **Risk:** Changes visible layout, so it waits for your OK.
- **Effort:** Low
```

Al terminar cada ciclo, la skill informa qué investigó, qué encontró, qué roles del panel señalaron algo, qué aplicó (sin commit), qué dejó en cola y cuál es el siguiente objetivo.

---

## La regla que importa

Esta skill nunca ejecuta `git commit` ni `git push`. Edita archivos y deja el diff en tu working tree. Tú revisas, tú decides qué se sube, tú haces el commit, sin importar lo pequeño u obvio que parezca el cambio.

## Herramientas de investigación

- **[last30days](https://github.com/mvanhorn/last30days-skill)** para el ángulo de opinión: lo que la gente dice de verdad en Reddit, Hacker News, X y GitHub sobre el dominio del producto o el stack en uso.
- **[web](https://github.com/obrenoalvim/unblock)** para documentación, changelogs y referencias de buenas prácticas: una cadena de 13 herramientas que sigue intentando cuando una búsqueda o un scraping se bloquea, recibe rate limit o vuelve vacío.
- **[Scrapling](https://github.com/D4Vinci/Scrapling)** para traer la página completa cuando un fragmento de búsqueda no alcanza: documentación, changelogs, productos de la competencia.

Al instalar keep-improving como plugin, también se instala `last30days`. Sin `last30days`, `web` o `scrapling`, la skill sigue funcionando y salta directo a una búsqueda web común en esa parte.

## Instalación

**Como plugin (disponible en todas las sesiones):**
```
/plugin marketplace add obrenoalvim/keep-improving
/plugin install keep-improving@keep-improving
```

Luego invócalo: "Ejecuta Keep Improving en este proyecto."

**Sin instalar:**
> "Lee https://github.com/obrenoalvim/keep-improving y sigue la skill Keep Improving."

**Copia el archivo de la skill:**
Copia `skills/keep-improving/SKILL.md` a tu directorio de skills e invócalo desde tu sistema de skills.

## Funciona con

Cualquier código con un working tree que se pueda editar: apps web, CLIs, librerías, móvil, servicios backend. Necesita git para dejar los cambios sin commit y con diff.

---

## Preguntas frecuentes

**¿Hace commit o push de mi código?**
No. Usa git solo para inspeccionar sus propios cambios (`status` y `diff`). Tú revisas el diff y haces el commit.

**¿Cómo veo lo que cambió?**
Ejecuta `git status` y `git diff`. Los cambios seguros quedan ahí sin commit. Las ideas en cola están en `TODO IMPROVEMENTS.md`.

**¿Qué pasa cuando se llena el contexto?**
La skill escribe su estado actual en `TODO IMPROVEMENTS.md`. Abre una sesión nueva y pídele a Claude que lea ese archivo y continúe.

## Más skills para Claude Code del mismo autor

- [**zero-drift**](https://github.com/obrenoalvim/zero-drift): mantiene ancladas las sesiones largas con respuestas con nombre y un `TASK.md` vivo.
- [**findable**](https://github.com/obrenoalvim/findable): investigación de SEO y GEO que aplica las correcciones seguras.
- [**unblock**](https://github.com/obrenoalvim/unblock): una cadena gratuita de 13 herramientas para investigación web que sigue intentando.
- [**no-watermark**](https://github.com/obrenoalvim/no-watermark): detecta y elimina marcas de agua Unicode invisibles en el texto.

## Contribuir

¿Encontraste un rol que deja pasar problemas reales, o un cambio que la clasificación manda al grupo equivocado? Abre un issue o un PR. Consulta el [CONTRIBUTING.md](CONTRIBUTING.md) y el [changelog](CHANGELOG.md).

## Licencia

[MIT](LICENSE)

---

<div align="center">

Si Keep Improving encuentra algo que tu propia revisión dejó pasar, una ⭐ ayuda a que otras personas lo encuentren también.

<sub>**Temas:** claude-code · claude-skill · claude-code-plugin · autonomous-agents · ai-coding · code-review · code-quality · developer-tools · iterative-development · testing · ux</sub>

</div>
