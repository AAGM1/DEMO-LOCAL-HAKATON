# AgroCopilot Morelos — Demo local

Copiloto para productores de temporal de Morelos: le dices tu municipio y qué quieres sembrar, y te responde si te conviene según el historial de lluvia, con cultivos alternativos.

> Demo local del equipo **Addr-arpa** — Hackathon AWS desde Cero, Código Facilito 2026. La versión final usará Amazon SageMaker y Amazon Bedrock.

## Cómo correrlo

```
pip install -r requirements.txt
python app.py
```

Escribe algo como: *"Soy de Jojutla, quiero sembrar maíz, ¿me conviene?"*

## Qué hace

- **Veredicto por cultivo:** conviene / riesgoso / no conviene, según en cuántos temporales pasados (jun–sep) llovió lo que el cultivo necesita para un buen rendimiento.
- **Alternativas:** otros cultivos con más probabilidad de éxito, priorizando los que ya se siembran en el municipio (SIAP).
- **Pronóstico de El Niño / La Niña (manual):** filtra el historial a los años con esa fase.
- **Inicio de lluvias:** fecha típica y rango en que arranca el temporal 8 de cada 10 años.
- **Modo simulación:** responde como si fuera el 1 de enero de un año pasado (usando solo años anteriores) y compara contra lo que pasó en realidad.

## Datos

| Archivo | Contenido | Fuente |
|---|---|---|
| `data/dataset_temporal_morelos.csv` | Lluvia y temperatura por estación y año, 1955–2025 (54 estaciones) | CONAGUA / SMN (CLICOM), NOAA CPC (ONI, RONI) |
| `data/siap_morelos_temporal_pv.csv` | Producción de temporal por municipio y cultivo, 2003–2025 | SIAP / SADER |
| `data/cultivos_temporal_por_municipio.csv` | Cultivos sembrados por municipio, 2015–2025 | SIAP / SADER |
| `data/requerimientos_cultivos.csv` | Agua necesaria por cultivo | FAO Land & Water |

Datos crudos y proceso completo: [recopilacion-datos-hakaton](https://github.com/AAGM1/recopilacion-datos-hakaton)

## Limitaciones conocidas

- Las probabilidades salen del **historial**, todavía no de un modelo entrenado. Siguiente paso: regresión logística en SageMaker.
- Solo evalúa si **falta** agua, no si sobra.
- Con El Niño o La Niña seleccionados, algunos municipios quedan con pocas temporadas (<15); esos porcentajes son poco confiables.
- Evalúa 6 cultivos: maíz, sorgo, frijol, cacahuate, jitomate y tomate verde (el tomate verde usa el dato de agua del jitomate como aproximación).