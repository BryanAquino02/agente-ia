# Agente de Eventos Educativos — Perú

Agente autónomo que detecta, extrae y estructura eventos gratuitos con certificado para estudiantes peruanos, usando web scraping y LLMs.

---

## ¿Qué hace?

Corre automáticamente cada 24 horas y:

1. Scrape fuentes de eventos (Eventbrite, LinkedIn, universidades peruanas)
2. Usa un LLM para extraer y estructurar la información relevante de cada evento
3. Descarta duplicados y eventos ya vencidos
4. Guarda los resultados limpios en una base de datos PostgreSQL (Supabase)

El output es una tabla de eventos reales, estructurados y listos para consumir desde cualquier frontend o dashboard.

---

## Stack

- **Python** — lenguaje principal
- **BeautifulSoup** — scraping de fuentes web
- **Groq API (LLaMA 3.1)** — extracción estructurada de datos con LLM
- **Supabase (PostgreSQL)** — almacenamiento de eventos
- **GitHub Actions** — automatización de la ingesta cada 24 horas

---

## Estructura del proyecto

```
agente-ia/
├── scraper.py        # Descarga HTML de las fuentes definidas
├── extractor.py      # Extrae campos del evento usando LLM
├── pipeline.py       # Orquesta scraping → extracción → guardado
├── db.py             # Conexión y operaciones con Supabase
├── requirements.txt
└── README.md
```

---

## Estado

🚧 En construcción — MVP en desarrollo.

---

[Ver pipeline completo con resultados reales](https://colab.research.google.com/drive/1iPnlNphRxmm9faaNJABm31CZbH6DBd21?usp=sharing)

## Autor

Bryan Perez Aquino — Estudiante de Data Science & IA, ISIL
