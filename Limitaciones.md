# Limitaciones

Lo que conviene tener presente al usarlo o presentarlo.

## Precisión

- **El rol se equivoca alrededor de 1 de cada 5 veces** en las imágenes de prueba, que también vienen de internet. En salones reales puede ser peor.
- **El modelo aprendió de fotos de la web.** Los uniformes, los ángulos y los lugares pueden ser distintos a los de sus salones.
- **Se fija en lo que parece, no en lo que hace la persona.** En una foto de prueba, una persona con escoba sale como Aseo, pero unos estudiantes recogiendo basura salen como Estudiante.
- **Personas muy tapadas o muy pequeñas.** Con fotos muy reducidas o personas casi ocultas se pierden detecciones. Usa fotos de buena resolución.
- **Algunas personas quedan como Indeterminado.** Se cuentan, pero sin rol. En la foto de prueba con 15 estudiantes y 1 persona de aseo, el resultado fue 14 estudiantes, 1 de aseo y 1 indeterminado.
- **El porcentaje de capacidad cuenta a todas las personas**, incluidas las de aseo y seguridad.

## Funcionamiento

- Los resultados no se guardan: al recargar la página se pierden.
- Se analiza una foto a la vez.
- Solo admite JPG, PNG y WebP de hasta 15 MB. Las fotos HEIC de iPhone hay que convertirlas.
- Los salones están fijos en el código.
- `pnpm build` genera la página, pero el reenvío a la API solo existe con `pnpm dev`.

## Seguridad y uso

- La API no tiene usuarios ni contraseñas. Está pensada para ejecutarse en un PC local.
- Es un ejercicio de clase. El análisis legal de usar cámaras y reconocer roles en aulas reales no se aplicó en esta versión, así que no debe usarse con personas reales sin su autorización.
- El dataset viene de búsquedas en internet y no debe redistribuirse.
