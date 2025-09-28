# Actividad1: App Web Simple con Flask

## Descripción
Esta es una aplicación web sencilla creada con Python (Flask) y CSS. Permite ingresar un nombre en un formulario y devuelve un saludo personalizado como "Hola [nombre]".

## Requisitos
- Python 3.12.3
- Flask (instalado via pip)
- Entorno: Ubuntu 24.04 (probado), pero compatible con otros sistemas.
- Para Docker: Docker 27.4.0 o superior.

## Instalación y Ejecución Local
1. Clona el repositorio:
git clone https://github.com/tu-usuario/actividad1.git
cd actividad1

2. Crea y activa un entorno virtual:
python3.12 -m venv venv
source venv/bin/activate

3. Instala dependencias:
pip install -r requirements.txt

4. Ejecuta la app:
python app.py

5. Abre `http://localhost:5000` en un navegador.

## Docker
- Imagen disponible en Docker Hub: `tu-usuario/actividad1:latest`
- Construye localmente: `docker build -t actividad1 .`
- Ejecuta: `docker run -p 5000:5000 actividad1`

## Autor
[Tu nombre o usuario]

## Licencia
MIT License (o la que prefieras).
