# Weather App

## Requisitos

- Crear página de clima.
- Se ha de poder buscar una localización rellenando el campo en un form.
- Se ha de poder mostrar la temperatura en Farenheit y Celsius con un toggle.
- Se ha de cambiar el look de la página de forma dinámica con los datos (por ejemplo, cambiando el color fondo y/o añadiendo imágenes del tiempo).
- Utilizar promesas.
- Utilizar async/await.
- Utilizar Visual Crossing Weather API para obtener datos del clima.
- Escribir funciones que procesan los datos del JSON y devuelven un objeto con tan solo los datos necesarios para la app.
- Configurar una form que permita a los usuarios escribir una localización y que obtengan la información del clima.
- Mostrar la información en pantalla.
- Utilizar importación dinámica para mostrar iconos.
- Añadir estilo.
- Añadir un componente 'loading' para mostrar cuando la información todavía no ha llegado a pantalla. Se peude utilizar DevTools para simular velocidades de red.

## 1 - Next Steps 
- Explorar API
- Explorar que datasets necesitaré
- Empezar a extraer endpoints
- Empezar a pensar en la lógica y separación de responsabilidades

### 1.1 - Datos necesarios

- Pronóstico Actual:
    - Icono clima
    - Temperatura actual (F/ºC)
    - Descripción clima (soleado/nublado/lluvioso/...)
    - Fecha

- Pronóstico diario -> Las 7 siguientes horas(incluida la actual)
    - Hora
    - Temperatura (F/ºC)

- Pronóstico semanal -> Los 7 siguientes dias (incluidos el actual)
    - Dia
    - Icono clima
    - % Lluvioso
    - Temperatura mínima
    - Temperatura máxima

## 1,2 - Dinamismo imagen
- Objeto privado key-valu
    - key: nombre del tipo de clima (Ha de coincidir con el contrato de la API)
    - value: ruta asociada a la imagen

