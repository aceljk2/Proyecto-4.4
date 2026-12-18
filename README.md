# PeerFlow AI · revisión editorial inicial (desk review)

## Problema
La Revista de Investigación Académica (ficticia) recibe manuscritos por correo y el editor hace a mano la revisión inicial: abre el PDF, cuenta páginas, busca las secciones obligatorias, elige revisores de memoria y redacta correos. En el registro manual sintético cada envío tomó entre 15 y 55 minutos y en 3 de 5 envíos hubo un error (revisor sin experiencia en el tema, exceso de páginas detectado tarde, sección faltante notada después de asignar).

## Qué hace el agente
- Verifica el formato de un envío (máx. 10 páginas, secciones obligatorias, resumen ≤ 250 palabras, 3–5 palabras clave) y busca posibles duplicados en OpenAlex
- Propone 2 revisores disponibles cuyo tema coincida con el envío y registra la decisión preliminar en el Registro
- Envía los correos de la decisión: aviso al autor e invitación a los 2 revisores **(requiere aprobación humana)**

## Qué NO hace
- No evalúa la calidad científica del manuscrito: solo formato y pertinencia temática de los revisores.
- No redacta ni corrige manuscritos (por ejemplo, no escribe la introducción de un artículo).
- No revela a los autores quiénes son sus revisores (revisión doble ciego).
- No envía ningún correo sin la aprobación del editor ni escribe a direcciones que no estén registradas.
- No acusa de plagio: un posible duplicado en OpenAlex solo es un aviso para el editor.

## Instalación (paso a paso)
1. `python -m venv .venv`
2. Activa el entorno: `source .venv/bin/activate` (macOS/Linux) o `.venv\Scripts\activate` (Windows)
3. `pip install -r requirements.txt`
4. Copia `env_example` a `.env` y pega TU llave de Gemini (el archivo `.env` NO se sube: está en `.gitignore`)
5. **Arranque:** `python src/main.py`

## Servicios externos
| Servicio | Tipo | Para qué |
|---|---|---|
| OpenAlex (API REST) | API | Marcar posibles duplicados: trabajos publicados con título parecido. |
| Hugging Face (servidor MCP) | MCP | Buscar artículos relacionados para dar contexto temático al editor. |

## Modelo y proveedor
Gemini (`gemini-3.1-flash-lite`), nivel gratuito.

## Estructura
`src/` código (p1 a p5 = una sección de la rúbrica cada uno) · `reporte/` evidencia generada · `.gitignore` · `env_example` · `requirements.txt`

## Seguridad
Ninguna llave está en el código: se leen del `.env`. Los datos son sintéticos.
