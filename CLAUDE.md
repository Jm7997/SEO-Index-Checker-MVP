# MicroSaaS_SEO

SEO Index Checker MVP: app Streamlit que comprueba la indexación de URLs en Google (Search Console API).

## Stack y comandos
- Python + Streamlit, pandas, google-api-python-client / google-auth-oauthlib.
- Ejecutar: `streamlit run app.py` (puerto 8501; ver `.claude/launch.json`).
- Dependencias: `pip install -r requirements.txt`.

## Estructura
- `app.py`: interfaz Streamlit. `seo_checker.py`: lógica de comprobación. `index_results.json`: resultados.
- `privacidad.md`, `terminos.md`, `google8bf...html`: legal/verificación de Google.

## Reglas
- `credenciales.json` es secreto: no leerlo, no mostrarlo, no subirlo a git.
- Optimizar llamadas a la API (cuotas de Google).
