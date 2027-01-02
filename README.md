# Próximo Saque

[![Publicar sitio](https://github.com/diegonom1/proximo-saque/actions/workflows/deploy.yml/badge.svg)](https://github.com/diegonom1/proximo-saque/actions/workflows/deploy.yml)
[![Actualizar datos](https://github.com/diegonom1/proximo-saque/actions/workflows/actualizar.yml/badge.svg)](https://github.com/diegonom1/proximo-saque/actions/workflows/actualizar.yml)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-blue)](LICENSE)

Sitio de aficionados para seguir a la Selección Mexicana femenil de voleibol y a cada seleccionada con su club. Se actualiza solo dos veces por semana: agentes de IA buscan los datos, reglas en código deciden qué se publica y yo reviso cada semana los cambios de la plantilla y los perfiles.

**[Ver el sitio →](https://diegonom1.github.io/proximo-saque/)**

| | |
|---|---|
| **Mi rol** | Proyecto personal. Definí la idea, el contenido, las reglas de los datos y cómo debía funcionar, y reviso los cambios cada semana. El código lo escribí con asistencia de IA. |
| **En producción** | En línea en GitHub Pages, con corridas automáticas cada lunes y jueves desde noviembre de 2026. |
| **Calidad** | 750 pruebas con Vitest, 62 del programa de fotos en Python y revisión de tipos sin errores. |

![Recorrido por el inicio y paso de la tarjeta de una jugadora a su perfil](docs/capturas/demo.gif)

## Qué resuelve

Las seleccionadas juegan en clubes y ligas de varios países. Para saber cuándo juega cada una hay que buscar en muchas páginas, en distintos idiomas y con horarios de otras zonas.

Próximo Saque junta todo en un solo lugar y convierte cada partido a tu hora: si abres el sitio en México, ves la hora de México.

## Funciones

- **Cuenta regresiva** al próximo partido o torneo de la Selección.
- **Plantilla y perfiles** con datos, próximos partidos, destacados, trayectoria y las fuentes de cada dato.
- **Agenda única** de clubes y Selección, con filtros por jugadora y por liga.
- **Calendarios `.ics`** para suscribirse a todos los partidos o a los de una sola jugadora, y botón de Google Calendar en cada partido.
- **Rankings** FIVB y NORCECA, y resultados de los últimos torneos.
- **Accesible:** se recorre con teclado, tiene textos y etiquetas para lector de pantalla, y quita las animaciones si el dispositivo pide movimiento reducido.
- **Pensado primero para celular**, con transiciones entre la tarjeta y el perfil.

## Capturas

| | Escritorio | Celular |
|---|---|---|
| **Inicio** | <img src="docs/capturas/inicio-escritorio.webp" width="560" alt="Inicio en escritorio, con la fecha del próximo torneo y la cuenta regresiva"> | <img src="docs/capturas/inicio-celular.webp" width="180" alt="Inicio en celular"> |
| **Plantilla** | <img src="docs/capturas/plantilla-escritorio.webp" width="560" alt="Plantilla en escritorio, con una tarjeta de color por jugadora"> | <img src="docs/capturas/plantilla-celular.webp" width="180" alt="Plantilla en celular"> |
| **Perfil** | <img src="docs/capturas/perfil-escritorio.webp" width="560" alt="Perfil de Sofía Maldonado en escritorio"> | <img src="docs/capturas/perfil-celular.webp" width="180" alt="Perfil de Sofía Maldonado en celular"> |
| **Agenda** | <img src="docs/capturas/agenda-escritorio.webp" width="560" alt="Agenda en escritorio, filtrada por una jugadora"> | <img src="docs/capturas/agenda-celular.webp" width="180" alt="Agenda en celular, filtrada por una jugadora"> |
| **Rankings** | <img src="docs/capturas/rankings-escritorio.webp" width="560" alt="Rankings FIVB y NORCECA en escritorio"> | <img src="docs/capturas/rankings-celular.webp" width="180" alt="Rankings FIVB y NORCECA en celular"> |

## Cómo se actualiza solo

```mermaid
flowchart TD
    A["GitHub Actions<br/>lunes y jueves"] --> B["Búsqueda con Tavily"]
    B --> C["Extracción con Gemini"]
    C --> D["Validación con Zod"]
    D --> E{"Reglas de fuentes<br/>y conflictos"}
    E -->|"Partidos, rankings, Selección<br/>y cambios de club claros"| F["Cambio directo en main"]
    E -->|"Plantilla, perfiles, clubes,<br/>ligas y torneos"| G["PR de revisión semanal"]
    E -->|"Sin fuente válida"| H["Se descarta y queda<br/>en el resumen"]
    G -->|"Lo apruebo"| I[("data/*.json")]
    F --> I
    I --> J["Build de Astro"]
    J --> K["GitHub Pages"]
```

La IA solo extrae datos de las páginas que encontró la búsqueda. Lo que se publica lo deciden reglas en código:

- **Sin fuente no hay dato.** La página citada debe venir en los resultados de esa búsqueda. Redes sociales, videos sueltos y portadas no cuentan. Un dato vacío nunca borra uno que ya existe.
- **Qué entra directo.** Los partidos, los rankings y los datos de la Selección. También un cambio de club, si lo anunció el club, la liga o la federación en los últimos 30 días y el texto nombra a la jugadora y al club nuevo.
- **Qué va a revisión.** Altas, bajas, datos de perfil, clubes, ligas, torneos y los cambios de club con evidencia más débil. Los lunes se juntan en un pull request que reviso yo.
- **Si dos fuentes se contradicen sobre el club, gana la más reciente.** Un partido ya guardado solo cambia de fecha, hora o rival si lo dice la liga, el club, la federación o Volleybox.
- **Radar de fichajes.** En cada corrida se buscan noticias recientes de cada jugadora, con palabras de fichaje en el idioma de su liga. Si aparece una, el lunes se revisa su perfil en esa misma corrida; el jueves solo su club, y el perfil completo queda primero para el lunes.
- **Issues automáticos.** Se abre uno cuando un cambio de club entró directo y otro cuando la temporada de una liga ya debió terminar o su calendario dejó de responder.
- **Las correcciones a mano siempre ganan** sobre lo que encuentren los agentes.

Los rankings se leen directo de la FIVB y de NORCECA, sin IA. Los jueves la corrida es más corta: verifica los partidos de los próximos 4 días, busca los de clubes sin partidos guardados y no toca el pull request.

## Fotos de las jugadoras

Un programa en Python prepara las fotos en mi computadora: detecta la cara, quita el fondo con [rembg](https://github.com/danielgatis/rembg) y genera la tarjeta, el fondo y el recorte de cada jugadora.

- **El modelo depende de la memoria disponible:** `birefnet-general` con 12 GB o más, `birefnet-general-lite` desde 8 GB e `isnet-general-use` desde 3 GB. Con menos, avisa y salta la foto.
- **El crédito es obligatorio.** Sin crédito la foto no se publica: el build la deja fuera y el sitio muestra las iniciales de la jugadora.

## Calidad

- **750 pruebas con Vitest en 32 archivos.** Cubren los agentes y sus reglas, la validación y fusión de datos, las fuentes, las zonas horarias, la agenda, los calendarios `.ics`, la cuenta regresiva y los textos del sitio.
- **62 pruebas del programa de fotos**, con `unittest` de Python.
- **Revisión de tipos** con TypeScript y `astro check`.
- **Agentes simulados:** la corrida completa se puede probar con respuestas guardadas, sin gastar créditos ni escribir datos.

## Tecnologías

| Herramienta | Para qué se usa |
|---|---|
| [Astro](https://astro.build/) | Genera el sitio estático y optimiza las imágenes |
| TypeScript | Lógica del sitio y revisión de tipos |
| [GSAP](https://gsap.com/) y [Lenis](https://lenis.darkroom.engineering/) | Animaciones y scroll suave |
| View Transitions | Paso de la tarjeta al perfil, sin librerías |
| Node.js 24 | Orquestador de los agentes |
| [Tavily](https://tavily.com/) | Búsqueda en la web y lectura de páginas |
| [Gemini](https://ai.google.dev/) | Extrae los datos de esas páginas |
| [Zod](https://zod.dev/) | Valida lo que devuelve la IA y lo que lee el sitio |
| [Vitest](https://vitest.dev/) | Pruebas del sitio y de los agentes |
| Python, rembg y OpenCV | Recorte y preparación de fotos |
| GitHub Actions y Pages | Actualización programada, publicación y hosting |

## Desarrollo

Necesitas Node 24.

```
npm ci
npm run dev
```

La guía completa, con los comandos, las fotos y cómo corregir datos, está en [docs/DESARROLLO.md](docs/DESARROLLO.md). Las instrucciones de cada agente están en [agentes/](agentes/README.md).

## Aviso

Este es un sitio de aficionados, sin relación oficial con la Selección Mexicana, la Federación Mexicana de Voleibol ni los clubes. Las fotos son de sus autores y llevan su crédito en el sitio.

## Licencia

El código está bajo la licencia [MIT](LICENSE). La licencia cubre solo el código: las fotos, incluidas las que salen en las capturas, y los datos son de sus autores y fuentes.
