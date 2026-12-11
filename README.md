# Calculadora de Temperaturas

Aplicación web para convertir una temperatura ingresada en grados Celsius a grados Fahrenheit y Kelvin.

## Funcionalidades

- Conversión de Celsius a Fahrenheit y Kelvin.
- Validación para detectar valores vacíos o no numéricos.
- Conversión disponible mediante el botón **CALCULAR** o la tecla **Enter**.
- Los resultados anteriores se reemplazan al realizar una nueva conversión.
- Diseño adaptable para dispositivos móviles y escritorio.
- Compatibilidad con lectores de pantalla mediante mensajes y estados de validación accesibles.

## Fórmulas

- Fahrenheit: `°F = °C × 9/5 + 32`
- Kelvin: `K = °C + 273.15`

Ejemplo: `25 °C` equivale a `77 °F` y `298.15 K`.

## Tecnologías

- HTML5
- CSS3
- JavaScript
- Bootstrap 5

## Instalación y uso

No requiere instalación de dependencias.

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` en un navegador web.

También puedes iniciar un servidor local desde la carpeta del proyecto:

```powershell
python -m http.server 8000
```

Luego abre `http://localhost:8000` en el navegador.

## Uso

1. Escribe una temperatura en grados Celsius.
2. Presiona **CALCULAR** o la tecla **Enter**.
3. Consulta los resultados en Fahrenheit y Kelvin.

## Estructura del proyecto

```text
LAB-CONVERSION-TEMPERATURAS-CRISTHIAN-BELTRAN/
├── assets/
│   ├── favicon.svg
│   └── temperatura.jpg
├── index.html
├── script.js
├── style.css
└── README.md
```
