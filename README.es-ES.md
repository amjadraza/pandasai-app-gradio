

# 📖 PANDASAI APP

Una aplicación para interactuar con DataFrames de Pandas utilizando IA Generativa (LLMs). Esta aplicación está construida utilizando `gradio` como frontend y [`pandasai`](https://github.com/gventuri/pandas-ai) como un envoltorio de Python de alto nivel para hacer que los DataFrames sean conversacionales.

`pandasai` pone a disposición las APIs de `openai`, `HuggingFace` y `Azure` para capacidades de IA Generativa. 
Los usuarios pueden configurar su plataforma preferida para el backend. 

![Captura de pantalla de PandasAI App](Screenshot.png)

## 🔧 Características

- Subir archivos csv 📁(csv) y hacer preguntas sobre los datos cargados.
- Hacer preguntas sobre los datos
- Interactuar con tus datos como un humano

## 💻 Ejecución Local

1. Clona el repositorio📂

```bash
git clone https://github.com/amjadraza/pandasai-app-gradio.git
```

2. Instala las dependencias con [uv](https://github.com/astral-sh/uv) y activa el entorno virtual🔨

```bash
# Install uv if you haven't already
pip install uv

# Create a virtual environment and install dependencies using `uv` with `pyproject.toml` file

```bash
# Create a virtual environment
uv venv
source .venv/bin/activate

# Install dependencies from pyproject.toml
uv pip install -r pyproject.toml
```

3. Ejecuta el servidor de Gradio🚀

```bash
python src/main.py
```


## 🚀 Próximas Características

- [ ] Agregar soporte para más modelos (por ejemplo, HuggingFace, Azure).
- [ ] Agregar funcionalidad de creación de gráficos.
- [ ] Algunas observaciones generales sobre los datos cargados (por ejemplo, forma, encabezado, etc.).
- [x] Agregar soporte de Docker para ejecutar la aplicación en Docker
- [ ] Publicar la imagen de Docker en DockerHub para uso público
- [ ] Desplegar la aplicación en Google App Engine

## Enviar Comentarios

Dado que `pandasai` está en desarrollo activo y los LLMs a veces pueden fallar, por favor reporta tus comentarios para mejoras. 

## AVISO LEGAL

La aplicación Pandasai (en adelante, "la Aplicación") se proporciona únicamente con fines informativos. 
Los creadores y autores de la Aplicación no realizan representaciones ni garantías de ningún tipo, 
expresas o implícitas, sobre la integridad, precisión, fiabilidad, idoneidad o disponibilidad de la Aplicación o de la información, productos, servicios, 
o gráficos relacionados contenidos en la Aplicación.

No almacenamos ningún dato ni claves API. Los usuarios pueden actualizar las claves como parte de las mejores prácticas.

Este aviso está sujeto a cambios sin previo aviso. Es tu responsabilidad revisar este aviso periódicamente 
para cualquier actualización o cambio.
