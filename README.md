# AA13 — Ejercicios en HTML + JavaScript (archivos separados)

Este repositorio/paquete contiene **20 ejercicios** básicos de JavaScript, cada uno en **su propio archivo HTML** listo para abrirse directamente en el navegador.

> 👉 Recomendado: abrir con **Chrome** o **Edge**. No se requiere servidor: con doble clic alcanza.


## Estructura de archivos

- `ej01-introduccion.html` — **Introducción**: escribe nombre y edad en la página.
- `ej02-variables.html` — **Variables**: muestra nombre, edad y sueldo utilizando variables.
- `ej03-entrada-teclado.html` — **Entrada por teclado**: solicita nombre y email con `prompt` y los muestra.
- `ej04-secuencial-perimetro-cuadrado.html` — **Secuencial**: pide lado de un cuadrado y calcula perímetro.
- `ej05-if-simple-promedio.html` — **If simple**: calcula promedio de 3 notas; si `>= 7` muestra “Promocionado”.
- `ej06-if-compuesta-operaciones.html` — **If compuesta**: según `num1 > num2` muestra suma/diferencia o producto/división.
- `ej07-if-anidadas-todos-menores-a-10.html` — **If anidadas**: verifica si 3 números son **todos** menores que 10.
- `ej08-logicos-or-alguno-menor-a-10.html` — **Lógicos (OR)**: verifica si **alguno** de 3 números es menor que 10.
- `ej09-switch-traductor.html` — **Switch**: traductor simple (1–4) → house, table, dog, cat.
- `ej10-while-contador-por-11.html` — **While**: imprime 25 valores múltiplos de 11 (desde 0).
- `ej11-acumulador-promedio-alturas.html` — **Acumulador**: solicita 5 alturas y calcula el promedio.
- `ej12-do-while-suma-hasta-9999.html` — **Do/While**: acumula valores hasta ingresar `9999`; indica si la suma es <, = o > 0.
- `ej13-for-tabla-del-5.html` — **For**: imprime la tabla del 5 del 1 al 10.
- `ej14-funcion-cargar-enteros.html` — **Funciones**: imprime enteros desde un valor menor hasta uno mayor.
- `ej15-funciones-con-parametros-menor.html` — **Funciones con parámetros**: muestra el menor de tres números.
- `ej16-funcion-que-retorna-perimetro.html` — **Función que retorna**: devuelve perímetro de un cuadrado.
- `ej17-clase-date-formateada.html` — **Clase Date**: formatea y muestra la fecha actual (día de semana, día, mes, año).
- `ej18-clase-array-procesar-vector.html` — **Clase Array**: carga 8 enteros, calcula suma total, suma y cantidad de > 36.
- `ej19-clase-math-potencia-cubo.html` — **Clase Math**: eleva un número al cubo con `Math.pow`.
- `ej20-clase-string-contar-nombres.html` — **Clase String**: cuenta cuántos nombres se ingresan hasta escribir “Fin”.


## Cómo usar

1. **Descargá** el ZIP con todos los archivos (o copiá los HTML que necesites).
2. Abrí cualquier archivo `.html` con doble clic.
3. Seguí las instrucciones en pantalla (muchos ejercicios usan `prompt` o `alert`).

> 💡 Si vas a probar varios a la vez, abrilos en **pestañas** separadas.


## Requisitos

- Un navegador moderno (Chrome, Edge, Firefox, Safari).
- No se necesitan librerías externas ni conexión a internet.


## Notas y buenas prácticas

- Algunos ejercicios usan `document.write(...)`. Es correcto en contextos didácticos; en apps reales se prefiere manipular el DOM (por ejemplo, con `innerText`/`innerHTML`), pero aquí se mantiene el enfoque de clase.
- Los `prompt(...)` y `alert(...)` pueden ser bloqueados por el navegador si se abusa de ellos; si ves que no aparecen, revisá la configuración de la página.
- Todos los `parseInt(...)` y `parseFloat(...)` incluyen una base o conversión explícita cuando corresponde.
- Los archivos están nombrados con prefijo `ejXX-` para que sea **fácil ubicarlos** y mantener el orden.


## Sugerencias para evaluación/entrega

- Podés incluir una **página índice** (`index.html`) con enlaces a cada ejercicio para facilitar la navegación.
- Si necesitás adaptar la salida a un `div` en lugar de `document.write`, se puede refactorizar sin cambiar la lógica.


## Créditos

Preparado para fines didácticos por el equipo de práctica. Autor de la consigna: **AA13** (adaptado).
