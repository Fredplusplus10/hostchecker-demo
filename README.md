# HostChecker · Demo del informe mensual

![Gerente de un bar sonriendo con el portal de HostChecker abierto en el móvil y en el portátil](portada.jpg)

**Ver la demo:** https://fredplusplus10.github.io/hostchecker-demo/

HostChecker revisa las compras, el inventario, los escandallos y las ventas de un local de hostelería y le devuelve cada mes un informe: cuánto dinero se escapa, por qué y qué hacer. Esta demo enseña ese recorrido de principio a fin, con datos ficticios, en menos de un minuto.

## Qué puedes hacer en la demo

1. **Elegir un negocio** entre cuatro: una discoteca en Valencia, un pub en Madrid, un restaurante en Bilbao y un bar de tapas en Sevilla.
2. **Elegir cómo le fue al local este mes**: favorable, intermedio o desfavorable. Son 12 informes distintos.
3. **Ver lo que entrega el local**, en un visor de solo lectura:
   - el Excel del mes (las primeras filas de cada pestaña),
   - los escandallos de la carta,
   - un ticket de caja,
   - la foto del local.
4. **Pulsar «Subir y analizar»** y seguir el progreso.
5. **Abrir el informe** en «Mis envíos».

## Qué cuenta cada negocio

| Negocio | Lo que más pesa en el informe |
|---|---|
| Discoteca (Valencia) | Copas servidas que no se cobran, botellas premium paradas y un día flojo |
| Pub (Madrid) | Merma de la cerveza de barril y subida de precio del proveedor |
| Restaurante (Bilbao) | Raciones de ternera por encima del escandallo y un plato con el coste demasiado alto |
| Bar de tapas (Sevilla) | Subida del aceite, el menú del día y bollería parada |

## Qué trae cada informe

- **Lo que se escapa en euros**, con hasta tres acciones y la cuenta de cada una a la vista.
- **Dinero parado** en el almacén: no es pérdida, pero está inmovilizado.
- **Hasta dos oportunidades**: datos para decidir, no órdenes.
- **Lo que está bien**, lo que hay que revisar, los avisos sobre los datos y los datos usados.

## De dónde salen las cifras

Cada caso parte de un Excel ficticio, coherente con el tamaño del local, que se ha pasado por el motor de HostChecker. Ninguna cifra del informe está escrita a mano. Antes de publicar, un test automático rehace cada cuenta que se muestra y comprueba que coincide.

## Cómo está hecha

- **Un solo archivo, `index.html`**, con los estilos, el código, los datos, las fotos, el logo y la tipografía incrustados.
- **No hace ninguna petición a otros servidores**: sin cookies, sin analítica, sin formularios y sin fuentes ni librerías externas. Funciona sin conexión.
- Pensada para móvil y para escritorio. Se maneja con teclado y respeta la opción del sistema de reducir el movimiento.
- Lleva `noindex`: los buscadores no la indexan.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La demo completa |
| `portada.jpg` | La imagen de este README |
| `.nojekyll` | Hace que GitHub Pages publique `index.html` tal cual |

## Verla sin conexión

Descarga `index.html` y ábrelo con doble clic en cualquier navegador.

## Aviso

Los negocios, las personas, los productos y las cifras son ficticios. No aparece ninguna marca real.

\*Datos de demostración. Interfaz sujeta a posibles cambios.

Tipografía: Public Sans, © The Public Sans Project Authors, con licencia SIL Open Font License 1.1.
