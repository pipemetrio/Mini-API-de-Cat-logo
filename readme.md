# API de Catálogo de Productos

API RESTful desarrollada con FastAPI para la gestión y consulta de un catálogo de productos.

## Requisitos Previos

* Python 3.10 o superior.

## Instalación

1. Crear y activar un entorno virtual:

   En Windows:
   python -m venv venv
   venv\Scripts\activate

   En Linux / macOS:
   python -m venv venv
   source venv/bin/activate

2. Instalar las dependencias requeridas:
   pip install fastapi "uvicorn[standard]"

## Ejecución

Para iniciar el servidor en modo de desarrollo, ejecute el siguiente comando en la terminal:

uvicorn main:app --reload

La API estará disponible en la dirección local: http://127.0.0.1:8000

## Documentación de la API

Puede acceder a la documentación interactiva para probar los endpoints en:
* Swagger UI: http://127.0.0.1:8000/docs