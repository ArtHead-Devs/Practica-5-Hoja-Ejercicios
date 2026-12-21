# Práctica 5: Hoja de Ejercicios 4

Resolución de la Hoja de Ejercicios 4 de la asignatura **Bioinformática en laboratorio** (árboles filogenéticos). Los ejercicios se resuelven en un único cuaderno de Jupyter con [Biopython](https://biopython.org/) y [MUSCLE](https://github.com/rcedgar/muscle).

## Autores

- Pablo Cabeza Lantigua
- Fabio Nesta Arteaga Cabrera

## Contenido de los ejercicios

| Ejercicio | Tema | Qué hace |
|---|---|---|
| 1 | Hojas y árboles | Lee un árbol newick inventado (especies A-G), saca nodos, ramas, clados, ancestros comunes y distancias, y modifica nombres, longitudes y colores. |
| 2 | UPGMA | Alinea el citocromo c de 8 especies con MUSCLE, calcula distancias (identidad y BLOSUM62), construye árboles UPGMA y un dendrograma con scikit-learn. |
| 3 | UPGMA frente a NJ | Añade un ratón hipermutado (27.6 % de posiciones) y compara los árboles UPGMA y NJ. |

## Estructura del repositorio

```
.
├── datos/                Entradas: árbol newick (ejercicio 1) y FASTA de 8 y 9 especies
├── resultados/           Alineamientos de MUSCLE y árboles (newick y phyloXML)
├── T05 - ... Hoja de Ejercicios 4 (pub).pdf   Enunciado
├── ejercicios.ipynb      Cuaderno con la resolución
├── pyproject.toml        Dependencias
└── uv.lock               Versiones fijadas
```

## Requisitos

- Python 3.12 o superior.
- [uv](https://docs.astral.sh/uv/) como gestor de entornos y dependencias.
- Dependencias (en `pyproject.toml`): `biopython`, `pandas`, `numpy`, `matplotlib`, `scipy`, `scikit-learn` y `python-dotenv`. Para el cuaderno, `ipykernel`, `nbconvert` y `nbformat` (grupo de desarrollo).
- MUSCLE 5.3, solo para repetir los alineamientos.
- Conexión a internet solo si se borra el FASTA de 8 especies y hay que volver a descargarlo de UniProt.

## Instalación de MUSCLE

MUSCLE es un ejecutable independiente, no una librería de Python. Se descarga de <https://github.com/rcedgar/muscle/releases/tag/v5.3> y se guarda **fuera del repositorio**.

### Windows

1. Descarga [`muscle-win64.v5.3.exe`](https://github.com/rcedgar/muscle/releases/download/v5.3/muscle-win64.v5.3.exe).
2. Guárdalo en una carpeta, por ejemplo `C:/dev/BIOINFORMATICA/muscle/`.
3. Comprueba que funciona: `C:/dev/BIOINFORMATICA/muscle/muscle-win64.v5.3.exe -version`.

### Linux

```bash
mkdir -p ~/muscle
curl -L -o ~/muscle/muscle https://github.com/rcedgar/muscle/releases/download/v5.3/muscle-linux-x86.v5.3
chmod +x ~/muscle/muscle
~/muscle/muscle -version
```

En equipos ARM, el fichero es `muscle-aarch64.v5.3`.

## Instalación y ejecución

1. Clona el repositorio y entra en la carpeta.
2. Instala las dependencias con `uv sync`.
3. Crea un fichero `.env` en la raíz (está en `.gitignore`) con la ruta del ejecutable y tu correo:

   ```
   MUSCLE_EXE=C:/dev/BIOINFORMATICA/muscle/muscle-win64.v5.3.exe
   ENTREZ_EMAIL=tu_correo@ejemplo.com
   ```

   En Linux, por ejemplo `MUSCLE_EXE=/home/tu_usuario/muscle/muscle`.

   El correo solo hace falta para volver a descargar las secuencias, porque el NCBI exige identificarse en las consultas de Entrez.

4. Abre `ejercicios.ipynb` con el kernel de `.venv`, o ejecútalo entero con:

   ```bash
   uv run jupyter nbconvert --to notebook --execute --inplace ejercicios.ipynb
   ```

Los alineamientos están incluidos en `resultados/`. Si ya existen, MUSCLE no se vuelve a ejecutar. Para repetir uno, borra su fichero.

## Decisiones y notas

- **Identificadores.** Las secuencias usan nombres cortos sin tildes (`Chimpance`, `Raton`, `Atun`); la accesión de UniProt va en la descripción.
- **UPGMA de Biopython.** `DistanceTreeConstructor.upgma` promedia las distancias de dos grupos sin ponderar por su tamaño, así que en realidad calcula WPGMA. scikit-learn (`linkage="average"`) sí hace UPGMA. El cuaderno lo comprueba con scipy.
- **Alturas.** scipy y scikit-learn representan cada unión a la altura de la distancia entre grupos; Biopython, a la mitad.
- **NJ.** Se enraíza con la levadura como grupo externo.
- **Hipermutado.** Semilla fija (`random.seed(42)`): 29 de 105 posiciones cambiadas.

## Resultados principales

- Humano y chimpancé tienen el citocromo c idéntico; la levadura es la especie más lejana.
- El ratón hipermutado no se agrupa con el ratón ni con UPGMA ni con NJ. NJ lo muestra con una rama muy larga; UPGMA con BLOSUM62 llega a sacarlo fuera de la levadura.

## Licencia

Consulta el fichero [LICENSE](LICENSE).
