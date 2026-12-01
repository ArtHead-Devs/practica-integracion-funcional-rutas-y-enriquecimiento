# Práctica de Aula 3.2: Integración funcional, rutas y enriquecimiento

Resolución de la Práctica de Aula 3.2 de la asignatura **Bioinformática**. Continúa la práctica 3.1: la proteína de muestra (`PROTEINA_X`) es la lisozima C humana (gen `LYZ`, UniProt `P61626`). Se amplía su anotación con Reactome, se integra la información funcional en un esquema y una tabla, y se interpreta un enriquecimiento funcional con g:Profiler. Todo el trabajo está en un único cuaderno de Jupyter, `ejercicios.ipynb`.

## Autores

- Pablo Cabeza Lantigua
- Fabio Nesta Arteaga Cabrera

## Contenido de los ejercicios

| Ejercicio | Tema | Qué hace |
| --- | --- | --- |
| 1 | Continuación del caso y consulta de rutas | Comprueba que `PROTEINA_X` es idéntica a la entrada `P61626`, resume su anotación en UniProtKB (función, localización, términos GO y dominios) y consulta en Reactome sus rutas, con proceso principal, entidades relacionadas y evidencia |
| 2 | Integración funcional | Construye la tabla funcional integrada (fuente y evidencia de cada nivel) y el esquema gen/proteína → función molecular → proceso biológico → ruta → contexto funcional |
| 3 | Interpretación de enriquecimiento | Hace el enriquecimiento de una lista de genes con g:Profiler, comprueba a mano el p-valor del término principal, analiza los genes que contribuyen y la redundancia entre términos, rellena la tabla del enunciado y responde las cinco preguntas |

Al final del cuaderno está la conclusión final de 200 a 250 palabras que pide el enunciado.

## Estructura del repositorio

```
.
├── ejercicios.ipynb       Cuaderno con los cuatro ejercicios
├── enunciado.md           Enunciado de la práctica
├── datos/                 Respuestas de UniProt, Reactome y g:Profiler (caché del cuaderno)
├── resultados/            Tablas CSV y conclusión final
│   ├── rutas-reactome.csv              Registro de rutas (ejercicio 1)
│   ├── tabla-funcional-integrada.csv   Tabla funcional integrada (ejercicio 2)
│   ├── enriquecimiento-gprofiler.csv   Todos los términos significativos (ejercicio 3)
│   ├── tabla-enriquecimiento.csv       Tabla de tres filas del enunciado (ejercicio 3)
│   └── conclusion.txt                  Conclusión final en texto plano
├── figuras/               Esquema de integración y figura del enriquecimiento
├── .gitignore
├── .python-version        Versión de Python
├── LICENSE
├── README.md
├── pyproject.toml         Dependencias del proyecto
└── uv.lock                Versiones fijadas de las dependencias
```

Las consultas a las API solo se hacen si el fichero correspondiente no existe en `datos/`, así que el cuaderno se puede ejecutar sin conexión y siempre da los mismos resultados.

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Conexión a internet solo si se borran los ficheros de `datos/` o se cambia la lista de genes.
- Dependencias, definidas en `pyproject.toml`: `requests`, `pandas` y `matplotlib`. Para el cuaderno también se usan `ipykernel`, `nbconvert` y `nbformat`, incluidos en el grupo de desarrollo.

## Instalación y ejecución

1. Clona el repositorio y entra en la carpeta del proyecto.
2. Instala las dependencias:

   ```bash
   uv sync
   ```

3. Abre `ejercicios.ipynb` en VS Code o en Jupyter, selecciona el kernel del entorno `.venv` y ejecuta las celdas en orden. También puede ejecutarse entero desde la terminal:

   ```bash
   uv run jupyter nbconvert --to notebook --execute --inplace ejercicios.ipynb
   ```

## Decisiones y notas por ejercicio

### Ejercicio 1

- **Proteína de partida.** No se repite la práctica 3.1. Se toma su resultado (la entrada `P61626`) y se comprueba que la secuencia de `PROTEINA_X` es idéntica a la de UniProt (148 aminoácidos).
- **Fuentes.** La entrada de UniProtKB se descarga en JSON. Los términos GO y los dominios de InterPro y Pfam se leen de sus referencias cruzadas, con el código de evidencia de cada término GO.
- **Reactome.** Se usa la API ContentService: rutas de la proteína en humano, jerarquía de cada ruta, ficha (curada o inferida y referencias) y participantes. El servicio devuelve las rutas de nivel más bajo, que son las subrutas.
- **Registro.** Para cada ruta se indica el proceso principal (raíz de la jerarquía), la ruta intermedia, la subruta, las entidades relacionadas y la evidencia.
- **Resultado.** Tres rutas: `Antimicrobial peptides` y `Neutrophil degranulation`, dentro de la inmunidad innata, y `Amyloid fiber formation`, relacionada con la amiloidosis por variantes de LYZ. Las tres están curadas, no inferidas.

### Ejercicio 2

- **Elección de términos.** Para cada nivel del esquema se elige el término más representativo (`lysozyme activity`, `defense response to Gram-positive bacterium`, `azurophil granule lumen`) y se comprueba con `assert` que aparece en los datos del ejercicio 1.
- **Evidencia.** La tabla integrada indica el código de evidencia de cada afirmación. El proceso biológico es experimental (`IDA`) y la función molecular se infiere por homología (`IBA`), apoyada además por el dominio de InterPro.
- **Contexto patológico.** Se añade una fila con la enfermedad asociada a variantes del gen, aunque no forma parte de la función normal.

### Ejercicio 3

- **Lista de genes.** El enunciado dice que la facilita el profesorado, pero la página no incluye ninguna. Se usa una lista propia de diez genes de proteínas antimicrobianas: `LYZ`, `LTF`, `LCN2`, `MPO`, `ELANE`, `AZU1`, `DEFA1`, `CAMP`, `S100A8` y `S100A9`. `DEFA1` es ambiguo (`DEFA1` y `DEFA1B`) y g:Profiler no lo usa, así que quedan nueve. Se puede cambiar en la variable `GENES`.
- **Parámetros de g:Profiler.** Fuentes GO:BP, GO:MF y Reactome, corrección de Benjamini-Hochberg (`fdr`) con umbral 0,05 y fondo por defecto (todos los genes humanos anotados).
- **Comprobación a mano.** El p-valor del término principal se recalcula con la distribución hipergeométrica. Multiplicado por el factor de Benjamini-Hochberg, coincide con el FDR de g:Profiler.
- **Redundancia.** Se mide con el índice de Jaccard entre los genes de cada par de términos. Los 364 términos significativos se reparten en solo 60 conjuntos de genes distintos.
- **Limitación principal.** La lista se eligió conociendo el caso, así que el enriquecimiento en inmunidad innata es en parte circular. Además, LYZ aparece solo en el 8,5 % de los términos significativos.

### Conclusión final y exposición

- **Exposición.** El enunciado incluye la preparación de una exposición oral y su material de apoyo. La profesora indicó que no se realiza, así que no se incluye.
- **Conclusión.** Está redactada en una celda de texto del cuaderno, con las cifras obtenidas en los ejercicios anteriores (220 palabras). La misma conclusión está en `resultados/conclusion.txt`; es un fichero escrito a mano, así que el cuaderno no lo regenera.

## Licencia

Consulta el fichero [LICENSE](LICENSE).
