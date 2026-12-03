[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# sitemap-similarity-check

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`sitemap-similarity-check` es una herramienta de línea de comandos gratuita
y de código abierto que lee un sitemap, descarga las páginas con un rastreo
educado y mide cuánto se parecen entre sí de tres formas: página contra
página, sección contra sección y título contra título. Antes de comparar,
quita la interfaz (menú, encabezado, pie de página, barra lateral, banner de
cookies, botones para compartir, breadcrumb) y separa el texto que se repite
en la mayoría de las páginas, para que puedas ver tanto el texto propio de
la página como la plantilla que lo rodea.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

La herramienta imprime su informe en portugués de Brasil. Incluye stopwords
y un stemmer RSLP simplificado para el portugués de Brasil, y `--lang en`
cambia a stopwords en inglés.

## De un vistazo

| | |
|---|---|
| Qué es | Herramienta de línea de comandos que detecta contenido casi duplicado en un sitemap |
| Para quién es | Profesionales de SEO y editores que revisan páginas de plantilla (ciudad, nicho, variaciones de servicio), desarrolladores en CI/CD |
| Problema que resuelve | Las páginas de plantilla con el mismo texto y títulos distintos compiten por la misma búsqueda y no ofrecen un fragmento propio |
| Qué verifica | Página contra página (coseno TF-IDF), sección contra sección, título y H1 (Jaccard), texto de plantilla, lectura semántica opcional |
| Entrada | Sitemap, índice de sitemaps, `.xml.gz`, `robots.txt`, lista de URL (`--urls`) o carpeta de HTML local (`--html-dir`) |
| Salida | Informe en la terminal, CSV de pares, JSON, código de salida 1 con `--strict` |
| Requisitos | Python 3.9+, requests, beautifulsoup4, lxml (sentence-transformers opcional para `--semantic`) |
| Dónde se ejecuta | En tu máquina, descargando las páginas públicas con un rastreo cortés, sin enviar datos a ningún sitio |
| Idioma del informe | Portugués de Brasil (stopwords y stemmer para portugués, `--lang en` para inglés) |
| Limitaciones | La similitud léxica no juzga la calidad ni la intención de búsqueda, y la eliminación de la interfaz es heurística |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Similaridade de cosseno entre textos e páginas](https://lucasferrazseo.com/ferramentas/similaridade-de-cosseno/) |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Los sitios que crecen por plantilla (páginas de ciudades, páginas de nicho,
variaciones de servicio) tienden a repetir secciones enteras cambiando solo
un nombre. Dos páginas con el mismo texto y títulos distintos compiten por
la misma búsqueda, y ninguna de las dos le ofrece a un buscador o a un
sistema de IA un fragmento que solo se encuentre allí. Leer 30 o 200
páginas lado a lado para encontrar esas repeticiones es lento.
`sitemap-similarity-check` hace la parte mecánica: señala los pares de
páginas, las secciones repetidas y los títulos casi idénticos, y te deja la
decisión editorial.

## Qué verifica

1. **Página contra página.** TF-IDF con similitud de coseno sobre el
   contenido principal de cada página. Cada par recibe dos puntuaciones:
   `score_pagina`, sin el texto compartido por la mayoría de las páginas, y
   `score_bruto`, sobre todo el contenido principal. Un par se señala cuando
   cualquiera de las dos alcanza `--threshold` (0.80 por defecto). A partir
   de `--lsh-min` páginas (150 por defecto), MinHash/LSH con shingles de 5
   palabras elige los pares candidatos y el coseno se ejecuta solo sobre
   ellos.
2. **Sección contra sección.** Cada página se divide por H2 (y H3 con
   `--by-h3`). Las secciones de páginas distintas se comparan con TF-IDF y
   coseno (`--section-threshold`, 0.85 por defecto), y el informe muestra el
   heading de cada lado. Las secciones repetidas también se agrupan: "esta
   sección se repite en K páginas". Una sección con texto idéntico en más
   del 90% de las páginas (caja de autor, llamada a la acción fija) se lista
   una vez y queda fuera de la comparación (`--sitewide-ratio`).
3. **Título y H1.** Similitud de Jaccard de bigramas y trigramas de
   palabras, después de quitar el sufijo de marca que se repite en la
   mayoría de los títulos (`--title-threshold`, 0.60 por defecto).
4. **Texto de plantilla.** Los párrafos y frases presentes en más de
   `--boilerplate-ratio` de las páginas (0.5 por defecto) se cuentan como
   texto compartido. El informe muestra qué parte del contenido principal
   representan, los fragmentos más repetidos y las páginas que quedan con
   menos de `--min-words` palabras propias.
5. **Lectura semántica opcional.** Con `--semantic`, embeddings locales de
   `paraphrase-multilingual-MiniLM-L12-v2` (sentence-transformers), solo si
   la biblioteca está instalada. Sin ella, la herramienta avisa y sigue con
   la lectura léxica.

Los umbrales por defecto son puntos de partida ajustables. Google no publica
un porcentaje de duplicación, y ninguno de estos números es un límite de
Google. Lee los pares señalados antes de decidir si fusionar, reescribir o
mantener una página.

## Requisitos

Python 3.9 o superior, más `requests`, `beautifulsoup4` y `lxml` (ver
`requirements.txt`). `sentence-transformers` es opcional y solo lo usa
`--semantic`.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/sitemap-similarity-check.git
cd sitemap-similarity-check
pip install -r requirements.txt
```

## Uso

**1. Indica a la herramienta un sitemap.** Acepta un sitemap, un índice de
sitemaps, un archivo `.xml.gz` o un `robots.txt` con líneas `Sitemap:`.

```bash
python sitemap_similarity_check.py https://example.com/sitemap_index.xml --max-urls 30 --include "regioes-atendidas"
```

`--include` y `--exclude` reciben expresiones regulares que se comparan con
la URL. `--max-urls` (200 por defecto) limita el rastreo y `--delay` (1.0
segundo por defecto) define la pausa entre solicitudes. Ante un HTTP 429 la
herramienta espera y reintenta una vez, y luego registra el fallo.

**2. Lee el informe.** Una ejecución real contra 30 páginas de ciudades de
lucasferrazseo.com, abreviada con "...":

```
=== sitemap-similarity-check: https://lucasferrazseo.com/sitemap_index.xml ===
URLs na fila: 30 | páginas comparadas: 29 | fora por corpo vazio (< 50 palavras): 1 | falhas: 0
Boilerplate: 37 bloco(s) e 28 frase(s) presentes em mais de 50% das páginas, 18% do texto do corpo principal
  Trechos comuns mais repetidos:
    29/29 páginas  "no estudo científico com doi que publicou no zenodo, lucas ferraz acompanhou por..."
    ...
Leitura página x página: 406 pares (todos contra todos)

Página x página (TF-IDF cosseno >= 0.80, sem boilerplate ou corpo inteiro): 0 par(es)
Seção x seção   (TF-IDF cosseno >= 0.85): 470 par(es) em 270 seções de H2
                  29 seção(ões) idêntica(s) em mais de 90% das páginas ficaram fora da comparação, por exemplo "Quer um site profissional para atender clientes em"
Título/H1       (Jaccard 2-3-gramas >= 0.60): 1 par(es)

Seções repetidas, agrupadas (17 grupo(s); top 5):
  29 páginas | média 0.94 | "Conheça o especialista por trás da agência"
      ex.: /regioes-atendidas/criacao-de-sites-em-contagem/, /regioes-atendidas/criacao-de-sites-em-casa-branca/, /regioes-atendidas/criacao-de-sites-em-campo-grande/ ...
  10 páginas | média 0.90 | "O que dizem sobre nossa criação de sites em Contagem"
      ex.: /regioes-atendidas/criacao-de-sites-em-contagem/, /regioes-atendidas/criacao-de-sites-em-aracaju/, /regioes-atendidas/criacao-de-sites-em-confins/ ...
  ...

Top 5 títulos/H1 parecidos:
  0.64  "Criação de sites em Ouro Branco"  x  "Criação de sites em Ouro Preto"

(Limiares são ponto de partida ajustável, não limite do Google. Leia os pares antes de decidir.)
```

En esta ejecución ningún par de páginas superó 0.80: las páginas de
ciudades tienen texto propio. Lo que se repite es la sección del autor (a
propósito, la misma biografía en todas las páginas) y los bloques de
testimonios, que la herramienta agrupa para que la lista siga siendo
legible.

**3. Prueba en local, sin red.** La carpeta `examples/paginas/` tiene cinco
páginas ficticias (example.com), tres de ellas hechas con la misma
plantilla cambiando solo la ciudad:

```bash
python sitemap_similarity_check.py --html-dir examples/paginas
```

Salida real, abreviada:

```
Boilerplate: 4 bloco(s) e 9 frase(s) presentes em mais de 50% das páginas, 78% do texto do corpo principal
  ATENÇÃO  mais da metade do corpo principal é texto comum a muitas páginas. Em páginas de região ou de nicho feitas sobre template, esse já é o sinal de duplicação.
  ATENÇÃO  3 página(s) com menos de 50 palavras próprias depois de tirar o texto comum:
           reforma-belo-horizonte.html (11 de 207 palavras)
           ...
Página x página (TF-IDF cosseno >= 0.80, sem boilerplate ou corpo inteiro): 3 par(es)
...
Top 3 pares de página:
  0.98  reforma-betim.html  x  reforma-contagem.html  (sem boilerplate 0.68, corpo inteiro 0.98, título 0.56)
```

**4. Guarda los pares.** `--csv` escribe una fila por par (y por sección
repetida de ese par) con las columnas `url_a, url_b, score_pagina,
score_titulo, secao_a, secao_b, score_secao, score_bruto` (más
`score_semantico` con `--semantic`). `--json` guarda todo, incluidos los
fragmentos compartidos que se quitaron y las páginas con poco texto propio.

```bash
python sitemap_similarity_check.py https://example.com/sitemap.xml --csv pares.csv --json pares.json
```

**5. Otras fuentes.** Una lista de URL (una por línea) o páginas en inglés:

```bash
python sitemap_similarity_check.py --urls urls.txt --delay 2
python sitemap_similarity_check.py https://example.com/sitemap.xml --lang en --by-h3
```

**6. Úsala en CI/CD.**

```bash
python sitemap_similarity_check.py https://example.com/sitemap.xml --strict   # código de saída 1 se houver par acima do limiar
```

Con `--strict`, el código de salida es 1 cuando algún par de páginas o de
secciones alcanza su umbral.

## Preguntas frecuentes

**¿0.80 es el porcentaje que usa Google para considerar duplicada una página?**
No. Google no publica un porcentaje. 0.80 para páginas y 0.85 para
secciones son puntos de partida para revisar páginas de plantilla, y
conviene ajustarlos a tu sitio después de leer los primeros pares
señalados.

**¿Por qué dos puntuaciones de página?**
`score_bruto` compara todo el contenido principal y detecta páginas de
plantilla que solo se diferencian por un nombre. `score_pagina` ignora el
texto compartido por la mayoría de las páginas y muestra si el texto que
queda también es una copia. En un sitio donde todas las páginas son
variaciones de una plantilla, el texto compartido es el hallazgo en sí, por
eso el informe muestra su proporción y las páginas con poco texto propio.

**¿Ejecuta JavaScript?**
No. Lee el HTML que entrega el servidor. Una página que solo muestra su
texto en el navegador aparecerá con el cuerpo vacío.

**¿Se envían mis datos a algún sitio?**
No. La herramienta descarga las páginas públicas que le indicas y hace
todos los cálculos en tu equipo. `--semantic` también se ejecuta en local.

**¿Garantiza mejores posiciones después de corregir los pares?**
No. Muestra dónde las páginas se repiten entre sí. Qué fusionar, reescribir
o mantener es una decisión editorial, y ninguna herramienta controla cómo
un buscador posiciona una página.

## Limitaciones

La eliminación de la interfaz es heurística (nombres de etiquetas, clases e
ids comunes); un tema poco habitual puede dejar texto del menú o cortar
contenido real. El stemmer RSLP simplificado cubre los sufijos más
frecuentes del portugués, no el conjunto completo de reglas, y puede unir o
separar algunas palabras. La similitud léxica no juzga calidad ni intención
de búsqueda: dos páginas pueden compartir vocabulario y aun así responder a
preguntas distintas. `--semantic` necesita el modelo en disco; la primera
ejecución lo descarga a través de sentence-transformers.

## Metodología

La herramienta generaliza una verificación interna por shingles usada en
[lucasferrazseo.com](https://lucasferrazseo.com) para hacer cumplir la regla
de canibalización del sitio y revisar, antes de publicar, las páginas de
ciudades y de nicho hechas sobre una plantilla. La versión pública no tiene
ninguna regla específica de un sitio: la eliminación de la interfaz usa
patrones genéricos, y todos los umbrales son parámetros.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Embeddings e busca semântica em SEO na prática](https://lucasferraz.com/blog/embeddings-e-busca-semantica/) (artículo en lucasferraz.com): vectores, similitud de coseno y lo que Google documenta sobre la búsqueda semántica, con una prueba en Python para auditar contenido.
- [Similaridade de cosseno entre textos e páginas](https://lucasferrazseo.com/ferramentas/similaridade-de-cosseno/) (herramienta en línea gratuita de Lucas Ferraz SEO): similitud de coseno entre dos textos o dos URL en el navegador, con frecuencia, TF-IDF y fragmentos repetidos.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [sitemap-lastmod-audit](https://github.com/LucasFerrazSEO/sitemap-lastmod-audit): Auditoría de la precisión del lastmod del sitemap: fechas de compilación, valores inválidos o futuros, diferencias con la página.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encuentra consultas de Google Search Console repartidas entre dos o más URL del sitio.
- [serp-overlap](https://github.com/LucasFerrazSEO/serp-overlap): CLI que compara el top 10 de dos o más búsquedas para indicar si una sola página puede atenderlas.
- [internal-link-audit](https://github.com/LucasFerrazSEO/internal-link-audit): Crawler respetuoso de enlaces internos: páginas huérfanas, profundidad, anclas genéricas, nofollow y redirecciones.
- [keyword-density-report](https://github.com/LucasFerrazSEO/keyword-density-report): CLI de densidad de palabras clave y n-gramas más frecuentes, ajustada al portugués de Brasil.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/sitemap-similarity-check/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Ver [LICENSE](LICENSE).
