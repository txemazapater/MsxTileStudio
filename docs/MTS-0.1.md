# MTS · MSX Tile Studio Format

**Borrador 0.1 para discusión** · Perfil SCREEN 4 · MSX2 y MSX2+

El objetivo es que dos herramientas independientes puedan intercambiar un escenario y producir los mismos bytes para un lector Z80. El editor, el motor, la distribución de VRAM y el mapper quedan fuera del contrato.

MTS identifica la familia. Se proponen `.mts.json` para edición y `.mtsb` para el binario. Evitamos la extensión aislada [ .mts](https://fileinfo.com/extension/mts) por su uso en vídeo. Los nombres aún pueden cambiar.

## 1. Qué representa un fichero

Un escenario rectangular finito con una capa gráfica, un banco de 1 a 256 patrones de 8 × 8 y una capa opcional de materiales. El origen es la esquina superior izquierda. X aumenta a la derecha e Y hacia abajo. Cada matriz se recorre por filas, con X como dimensión rápida. Las dimensiones se expresan en casillas.

El índice gráfico 0 representa un patrón normal. Si se desea un fondo vacío se define expresamente. Un índice de material es independiente del gráfico. Cero significa ausencia de material y los valores 1 a 255 tienen el significado acordado por el juego. La ausencia de capa equivale a todos ceros. No se infieren colisiones a partir del color.

## 2. Fuente editable

JSON UTF-8 sin BOM, sin claves duplicadas. Ejemplo completo de dos patrones con una plataforma de dos casillas.

```json
{
  "format": "MTS",
  "version": "0.1",
  "screen": 4,
  "width": 3,
  "height": 2,
  "tiles": [
    {"pattern": "0000000000000000", "color": "1111111111111111"},
    {"pattern": "FF81422418244281", "color": "F131313131313131"}
  ],
  "map": [[0, 0, 0], [1, 1, 0]],
  "materials": [[0, 0, 0], [1, 1, 0]]
}
```

Todos los campos del ejemplo son obligatorios salvo `materials`. Opcionalmente `palette` contiene 64 dígitos hexadecimales con las 16 entradas de la paleta. Cada entrada ocupa dos bytes en orden 0RRR0BBB, 00000GGG. Si se omite, el juego conserva su paleta. El aspecto exacto requiere acordar esa paleta.

El índice de un patrón es su posición en `tiles`, empezando en cero. Cada cadena de patrón y color contiene 16 dígitos hexadecimales, dos por fila de arriba abajo. Se admite mayúscula o minúscula. El bit 7 corresponde al píxel izquierdo. Un bit a uno selecciona el nibble alto del color de su fila y un cero el bajo. No se reordenan ni deduplican patrones al compilar. El optimizador debe actualizar las referencias si el usuario solicita esa operación.

Las matrices deben tener exactamente `height` filas de `width` enteros cada una. Los índices gráficos deben existir y los materiales caber en un byte. Rechazar campos desconocidos en esta revisión para evitar pérdidas silenciosas.

## 3. Binario propuesto

Enteros sin signo, little-endian, sin relleno. Cabecera fija de 12 bytes. Los offsets de la tabla son decimales.

| Offset | Bytes | Campo | Valor |
|---:|---:|---|---|
| 0 | 4 | Firma | ASCII MTSB |
| 4 | 1 | Mayor | 0 |
| 5 | 1 | Menor | 1 |
| 6 | 1 | Modo | 4 |
| 7 | 1 | Indicadores | bit 0 paleta, bit 1 materiales. Resto cero |
| 8 | 2 | Ancho | 1 a 65535 |
| 10 | 2 | Alto | 1 a 65535 |

Después de la cabecera se escribe un byte N−1, donde N es el número de patrones. FF representa 256. A continuación van estos datos en orden fijo.

| Sección | Longitud en bytes |
|---|---:|
| Paleta si bit 0 activo | 32 |
| Patrones concatenados por índice | 8 × N |
| Colores concatenados por índice | 8 × N |
| Mapa gráfico | ancho × alto |
| Materiales si bit 1 activo | ancho × alto |

Esta disposición permite leer cada tabla de forma contigua. El motor decide si replica patrones por banco vertical y qué ventana carga en la PNT. La celda (x,y) está a `y × ancho + x` bytes del inicio de su capa. El formato no presupone que todo quepa en RAM. Calcular longitudes con aritmética comprobada de 64 bits en el PC y verificar los límites del destino antes de cargar.

## 4. Vector de prueba

El ejemplo JSON debe producir exactamente 57 bytes. Cada línea representa una sección, sin separadores en el binario.

```text
4D 54 53 42 00 01 04 02 03 00 02 00
01
00 00 00 00 00 00 00 00 FF 81 42 24 18 24 42 81
11 11 11 11 11 11 11 11 F1 31 31 31 31 31 31 31
00 00 00 01 01 00
00 00 00 01 01 00
```

Casos negativos independientes para el lector. Rechazar si falta el último byte, si el byte de offset 7 vale 82h o si el primer índice del mapa (offset 45) vale 02h. Rechazar asimismo firma, versión o modo incompatibles, dimensiones nulas, bits de paleta reservados activos y datos sobrantes.

## 5. Decisiones pendientes antes de estabilizar

- Comparar el orden fijo con un directorio de secciones para objetos, capas adicionales, metatiles y bancos compartidos.
- Medir acceso aleatorio y tamaño con datos sin comprimir, RLE por fila y sectores. El ejemplo 0.1 usa datos sin comprimir.
- Valorar una extensión binaria compatible con nombres 8.3 de MSX-DOS.
- Evaluar importación de Red mediante SC4 y PAL. Una captura de VRAM no conserva por sí sola el significado de los materiales.
- Al importar desde [Tiled](https://doc.mapeditor.org/en/stable/reference/global-tile-ids/), traducir los identificadores globales y sus transformaciones. Reservar un patrón vacío explícito para sus celdas vacías.
- Contrastar el intercambio con herramientas existentes como [MSXJuanEditor](https://github.com/antxiko/MSXJuanEditor). No se declara compatibilidad hasta probarla.
- Validar con dos lectores independientes y un escenario mayor que una pantalla antes de publicar una versión estable.
