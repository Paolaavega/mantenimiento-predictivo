# mantenimiento-predictivo

# Mantenimiento predictivo con machine learning

Proyecto personal para practicar ciencia de datos aplicada a manufactura. La idea es usar datos de sensores de máquinas para estimar cuándo una máquina tiene riesgo de fallar, y así poder repararla antes de que detenga la producción.

## Estado del proyecto
 En desarrollo.

 El proyecto se planeo de la siguiente manera:

- [x] Configuración del repo y del entorno virtual
- [x] Carga del dataset
- [ ] Exploración de datos y análisis de fallas
- [ ] Consultas en SQL
- [ ] Modelo base (línea de comparación)
- [ ] Red neuronal con TensorFlow
- [ ] Dashboard en Power BI
- [ ] App interactiva con Streamlit

## Dataset

[AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset): 10,000 registros y 14 columnas con mediciones de proceso (temperatura del aire y del proceso, velocidad de rotación, torque y desgaste de herramienta) y una columna que indica si hubo falla (`Machine failure`).

## Tecnologías

- Python
- pandas
- Jupyter Notebook
- TensorFlow (próximamente)
- SQL / MySQL (próximamente)
- Power BI (próximamente)
- Streamlit (próximamente)

## Estructura del repo

```
mantenimiento-predictivo/
├── data/                  # dataset (CSV)
├── 01_exploracion.ipynb   # exploración inicial de datos
├── requirements.txt       # librerías necesarias
└── README.md
```

## Cómo correrlo

1. Clona el repo:
   ```
   git clone https://github.com/Paolaavega/mantenimiento-predictivo.git
   cd mantenimiento-predictivo
   ```
2. Crea y activa un entorno virtual (Windows):
   ```
   python -m venv venv
   venv\Scripts\activate
   ```
3. Instala las librerías:
   ```
   pip install -r requirements.txt
   ```
4. Descarga el dataset y guárdalo en la carpeta `data/`.
5. Abre `01_exploracion.ipynb` con Jupyter o VS Code.

## Autora

Paola Vega, estudiante de Ingeniería en Sistemas Computacionales en la UACJ.
