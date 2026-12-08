# documentador-jcl

Script en **Python** que genera documentación en **Markdown** a partir de archivos **JCL** (Job Control Language de z/OS).

Por cada archivo `.jcl` de una carpeta genera un `.md` con el mismo nombre, que incluye:

* El nombre del **JOB**
* Cada **paso** (`EXEC`) con su programa y una descripción de las utilidades más comunes (IEFBR14, SORT, IDCAMS, IEBGENER, IEBCOPY, IKJEFT01, DSNUTILB, etc.)
* Los **comentarios** (`//*`) que preceden a cada paso
* Una tabla con los **datasets** (`DD`) de cada paso

## Objetivo

- Generar en segundos la **documentación de los jobs JCL** de un sistema mainframe, que casi nunca está al día.
- No necesita instalar nada: es un solo script de Python sin dependencias externas.

## Requisitos

* Python 3.8 o superior
* No usa librerías externas

## Uso

```bash
git clone https://github.com/facundogirardi/documentador-jcl.git
cd documentador-jcl
python documentador.py jcl
```

El script recibe la carpeta que contiene los `.jcl` y guarda cada `.md` al lado de su `.jcl`. Los archivos se leen y se escriben en UTF-8.

## Ejemplo

La carpeta [`jcl/`](jcl/) tiene un JCL de ejemplo ([`ejemplo.jcl`](jcl/ejemplo.jcl)) y la documentación que genera el script ([`ejemplo.md`](jcl/ejemplo.md)).

## Agregar programas

Las descripciones de los programas están en el diccionario `PROGRAM_DESCRIPTIONS` de `documentador.py`. Para documentar otro programa alcanza con agregar una entrada:

```python
PROGRAM_DESCRIPTIONS = {
    ...
    "MIPGM01": "Descripción del programa propio.",
}
```

## Flujo de trabajo con Git

- `main` es la rama estable: siempre compila y pasa los tests.
- Cada cambio se hace en una rama corta que sale de `main`, con un prefijo según el tipo: `feat/`, `fix/`, `docs/` o `chore/`.
- Los commits son chicos y describen qué cambia y por qué (por ejemplo, `fix: redondeo de importes negativos`).
- Se abre un Pull Request contra `main`. GitHub Actions corre compilación con varias versiones de Python y una corrida del documentador sobre los JCL de ejemplo. Se mergea solo con el CI en verde.

```bash
git switch main && git pull
git switch -c feat/mi-cambio
# cambios + tests; antes de subir, lo mismo que corre el CI:
python -m compileall -q .
python documentador.py jcl
git add -A && git commit -m "feat: descripción del cambio"
git push -u origin feat/mi-cambio
gh pr create --fill
```

<!-- portfolio:start -->

---

### Más proyectos

Este repo forma parte de mi portfolio de **Go, Cloud (GCP), Python e IA aplicada a la modernización mainframe**.

| Proyecto | Qué hace | Stack |
|---|---|---|
| [legacy2go-ai](https://github.com/facundogirardi/legacy2go-ai) | Traduce Natural, COBOL y JCL a Go idiomático usando Claude | Go · IA |
| [mainframe-mcp](https://github.com/facundogirardi/mainframe-mcp) | Servidor MCP para que agentes de IA analicen JCL de z/OS | Python · MCP |
| [recordlayout-web](https://github.com/facundogirardi/recordlayout-web) | Diseños de registro COBOL/Natural en la web ([demo](https://recordlayout-web-copognmqpa-uc.a.run.app/#ejemplo=MOVIM.cbl)) | Go · TypeScript · Cloud Run |
| [recordlayout](https://github.com/facundogirardi/recordlayout) | CLI de diseños de registro a JSON/CSV con totales | Go |
| [gcp-mainframe-ingest](https://github.com/facundogirardi/gcp-mainframe-ingest) | Pipeline serverless GCS → Eventarc → Cloud Run → BigQuery con Terraform | Go · GCP |
| [go-scraper](https://github.com/facundogirardi/go-scraper) | Crawler concurrente con CLI y versión web en tiempo real ([demo](https://go-scraper-web-copognmqpa-uc.a.run.app)) | Go · TypeScript · Cloud Run |
| [mfconv](https://github.com/facundogirardi/mfconv) | Conversor de archivos mainframe (EBCDIC, COMP-3) a CSV/JSONL | Rust |
| [go-para-natural](https://github.com/facundogirardi/go-para-natural) | Curso de Go para programadores Natural/ADABAS | Go |

[Perfil de GitHub](https://github.com/facundogirardi) · [CV](https://storage.googleapis.com/cv-facundo-2026/CV-Facundo-Girardi.pdf) · [LinkedIn](https://www.linkedin.com/in/facundo-girardi/)
<!-- portfolio:end -->
