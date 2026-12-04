# Panel de gastos

Un panel de una sola página que responde a una pregunta: **¿a dónde va nuestro dinero y hay algo que vaya en la dirección equivocada?**

## Qué muestra

De arriba abajo, por orden de importancia:

1. **Resumen.** Gasto total del periodo, variación del último mes frente al anterior (con flecha, color y una palabra: «Sube mucho», «Sube», «Estable» o «Baja») y la categoría que más crece.
2. **Tendencia mensual.** Una línea con el gasto total de cada mes y columnas con la categoría que más crece.
3. **Gasto por categoría.** Barras horizontales, de mayor a menor.
4. **Todos los gastos.** Tabla que se puede filtrar por categoría y mes, y ordenar por fecha o importe.

Bajo el título figura siempre hasta qué mes llegan los datos.

### Qué se marca en rojo

Una categoría se destaca cuando su gasto del último mes **sube más de un 25 % y más de 200 $** frente al mes anterior. Los dos umbrales están al principio del código (`UMBRAL_PORCENTAJE` y `UMBRAL_IMPORTE`) y se pueden cambiar.

### Cuánto fiarse de las cifras

El panel incluye un recuadro, «Qué conviene saber antes de fiarte de estas cifras», que se calcula solo con cada conjunto de datos. Señala importes vacíos, gastos que podrían estar repetidos, notas con dudas («reimbursed?», «check w/ finance») y si el último mes no está cerrado. Solo detecta esos casos: **no puede saber si falta algún gasto en el archivo.**

## Sobre los datos

Los datos incluidos (47 gastos, de enero a junio de 2026) son **ficticios**: los proveedores, los importes y las notas están inventados y solo sirven para enseñar cómo funciona el panel. Incluyen a propósito un gasto sin importe, algunos posibles repetidos y un mes sin cerrar, para que se vea cómo se avisa de cada caso.

## Cómo se usa

Es un único archivo, `index.html`, sin dependencias ni servidor. Se abre con doble clic en cualquier navegador moderno, también sin conexión. No envía datos a ningún sitio ni usa cookies, rastreadores ni recursos externos.

## Cómo se actualizan los datos

Los datos están incrustados en `index.html`, dentro del bloque:

```html
<script id="datos" type="text/plain">
Date,Vendor,Category,Amount,Notes
...
</script>
```

Para añadir un mes nuevo:

1. Prepara el CSV con estas columnas en la primera fila (en inglés o español): `Date/Fecha`, `Vendor/Proveedor`, `Category/Categoría`, `Amount/Importe`, `Notes/Notas`.
2. La fecha va como `AAAA-MM-DD` (por ejemplo `2027-01-15`) y el importe como número con punto decimal, sin el signo `$`. Un importe vacío se muestra como «Falta importe».
3. Sustituye el contenido del bloque `datos` por el CSV completo (todos los meses que quieras ver).
   Si pasas a datos reales, borra también la línea con `id="muestra"` (el aviso «Datos de muestra»).
4. Guarda, haz commit y súbelo al repositorio. Si el sitio está en Vercel conectado a GitHub, se vuelve a publicar solo.

Todo lo demás (totales, comparaciones, gráficos, alertas y avisos) se recalcula al abrir la página.

## Cómo se creó

El panel se diseñó y construyó con la ayuda de Claude, el asistente de IA de Anthropic, a partir de un plan acordado antes de escribir el código. Es HTML, CSS y JavaScript sin librerías; los gráficos son SVG dibujados por el propio código.
