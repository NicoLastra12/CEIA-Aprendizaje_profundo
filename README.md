# Aprendizaje Profundo - Especialización en Inteligencia Artificial (CEIA - FIUBA)

Este repositorio contiene los trabajos prácticos desarrollados durante la cursada de la materia Aprendizaje Profundo en la Facultad de Ingeniería de la Universidad de Buenos Aires (FIUBA).

## 📖 Contenido del Repositorio

| Trabajo | Tema | Carpeta | Ver notebook |
|---------|------|---------|--------------|
| TP 1 | Comparación de Gradiente Descendente y Adam en una función de costo no convexa. Predicción del gasto promedio de usuarios con redes neuronales | [`TP1/`](TP1/) | [Colab](https://colab.research.google.com/github/NicoLastra12/CEIA-Aprendizaje_profundo/blob/main/TP1/Lastra-Nicolas-TP1-Co27.ipynb) · [nbviewer](https://nbviewer.org/github/NicoLastra12/CEIA-Aprendizaje_profundo/blob/main/TP1/Lastra-Nicolas-TP1-Co27.ipynb) |
| TP 2 | Clasificación binaria de ingresos (Adult Census Income): MLP con embeddings vs. one-hot encoding | [`TP2/`](TP2/) | [Colab](https://colab.research.google.com/github/NicoLastra12/CEIA-Aprendizaje_profundo/blob/main/TP2/Lastra-Nicolas-TP2-Co27.ipynb) · [nbviewer](https://nbviewer.org/github/NicoLastra12/CEIA-Aprendizaje_profundo/blob/main/TP2/Lastra-Nicolas-TP2-Co27.ipynb) |
| TP 3 | _Pendiente_ | - | - |

> El notebook del TP1 incluye una animación interactiva que GitHub no puede mostrar, por lo que se recomienda verlo con nbviewer o Colab.

## 🛠️ Tecnologías Utilizadas

- Python 3.11
- PyTorch (con soporte CUDA 13.2)
- NumPy, Pandas, SciPy, Scikit-Learn, XGBoost
- Matplotlib, Seaborn
- Jupyter Notebooks
- [uv](https://docs.astral.sh/uv/) para la gestión del entorno

## ⚙️ Configuración del Entorno

Requisitos: tener [uv](https://docs.astral.sh/uv/getting-started/installation/) instalado.

```bash
git clone https://github.com/NicoLastra12/CEIA-Aprendizaje_profundo.git
cd CEIA-Aprendizaje_profundo
uv sync
```

`uv sync` crea el entorno virtual (`.venv`) con Python 3.11 e instala las versiones exactas definidas en `uv.lock`.

Para usar el entorno desde Jupyter, registrar el kernel:

```bash
uv run python -m ipykernel install --user --name ceia_aprendizaje_profundo --display-name "CEIA - Aprendizaje profundo"
```

Luego, seleccionar el kernel **CEIA - Aprendizaje profundo** desde Jupyter o VS Code.

### GPU

PyTorch se instala desde el índice de CUDA 13.2 (`cu132`), por lo que requiere una GPU NVIDIA con un driver que soporte CUDA 13.2 o superior (verificable con `nvidia-smi`). Para comprobar que la GPU está disponible:

```bash
uv run python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

## 📚 Material de la Materia

El material de clases oficial se encuentra en el [repositorio de la cátedra](https://github.com/FIUBA-Posgrado-Inteligencia-Artificial/aprendizaje_profundo).