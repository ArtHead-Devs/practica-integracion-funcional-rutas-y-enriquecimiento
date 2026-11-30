# Práctica de Aula 3.2: Integración funcional, rutas y enriquecimiento

Resolución de la Práctica de Aula 3.2 de la asignatura **Bioinformática**. Continúa la práctica 3.1: la proteína de muestra (`PROTEINA_X`) resulta ser la lisozima C humana (`LYZ`, UniProt P61626). Se amplía su anotación con Reactome, se integra la información funcional y se interpreta un enriquecimiento funcional.

El enunciado está en [`enunciado.md`](enunciado.md).

## Estructura del repositorio

```
.
├── practica-integracion-funcional-rutas-y-enriquecimiento.ipynb       Cuaderno con los cuatro ejercicios, ejecutado
├── enunciado.md           Enunciado de la práctica
├── datos/                 Respuestas de UniProt, Reactome y g:Profiler (caché del cuaderno)
├── figuras/               Esquema de integración y figura del enriquecimiento
├── resultados/            Tablas CSV y conclusión final
├── .python-version        Versión de Python
├── LICENSE
├── README.md
├── pyproject.toml         Dependencias del proyecto
└── uv.lock
```

## Flujo de ramas

- `main`: enunciado y configuración del proyecto.
- `develop`: integración de los ejercicios.
- `ejercicio-1`: continuación del caso y consulta de rutas en Reactome.
- `ejercicio-2`: integración funcional (esquema y tabla integrada).
- `ejercicio-3`: interpretación del enriquecimiento y preguntas.
- `ejercicio-4`: exposición, conclusión final y entregable.

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Acceso a internet la primera vez (se consultan las API de UniProt, Reactome y g:Profiler; las respuestas se guardan en `datos/`).

## Instalación y ejecución

```bash
uv sync
uv run jupyter lab practica-integracion-funcional-rutas-y-enriquecimiento.ipynb
```
