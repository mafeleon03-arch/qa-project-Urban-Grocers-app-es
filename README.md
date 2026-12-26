![Project Banner](banner.png)
# Urban Grocers | API Test Automation

## Descripción

Proyecto práctico de automatización de pruebas de API REST desarrollado durante mi formación en QA Engineering en TripleTen.

## Objetivo

Validar las reglas de creación de kits de productos mediante pruebas automatizadas del parámetro `name`, verificando el comportamiento de la API ante escenarios válidos e inválidos.

## Herramientas utilizadas

- Python
- Pytest
- Requests
- REST API
- JSON
- Git y GitHub

## Cobertura de pruebas

| Tipo de prueba | Cantidad |
|---|---:|
| Escenarios positivos | 5 |
| Escenarios negativos | 4 |
| Total | 9 |

## Técnicas aplicadas

- Análisis de valores límite.
- Particiones de equivalencia.
- Pruebas positivas y negativas.
- Validación de campos obligatorios.
- Validación de tipos de datos y caracteres especiales.
- Verificación de códigos HTTP y respuestas JSON.
- Autenticación mediante Bearer Token.

## Estructura del proyecto

- `configuration.py`: URL del servidor y endpoints.
- `data.py`: datos utilizados en las pruebas.
- `sender_stand_request.py`: funciones para enviar solicitudes HTTP.
- `create_kit_name_kit_test.py`: casos de prueba automatizados.

## Ejecución

1. Instalar las dependencias:

   `pip install pytest requests`

2. Configurar una URL válida del servidor Urban Grocers en `configuration.py`.

3. Ejecutar las pruebas:

   `pytest create_kit_name_kit_test.py -v`

## Resultados

El proyecto contiene 9 pruebas automatizadas, distribuidas en 5 escenarios positivos y 4 negativos.

Los resultados de ejecución quedan pendientes de verificar en un entorno funcional de Urban Grocers.

## Aprendizajes

- Diseño de pruebas automatizadas de API REST.
- Organización modular del código.
- Gestión de solicitudes HTTP autenticadas.
- Validación de reglas de negocio y respuestas del servidor.
- Reutilización de funciones y datos de prueba.

## Autora

María Fernanda León Rico  
QA Tester Junior | Functional & API Testing
