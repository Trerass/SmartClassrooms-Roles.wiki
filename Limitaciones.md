# Limitaciones

Lo que conviene tener presente al usarlo o presentarlo.

## Agente

- **Es tan bueno como su herramienta de visión.** No ve la foto: si la visión cuenta mal, el agente repite el error sin dudar. Con la foto de un evento real respondió "7 personas, todas estudiantes", pero había unas 9 personas y una de ellas era la expositora.
- **Necesita internet y una clave de NVIDIA.** Sin ellas, el análisis de fotos funciona, pero el asistente no responde. La capa gratuita de NVIDIA tiene un límite de uso.
- **Solo conoce el último conteo de cada salón.** No guarda historial, y si la API se reinicia, los conteos se pierden y hay que volver a procesar las fotos.
- **El límite de 6 llamadas corta comparaciones de todos los salones.** *"Compara la ocupación del 38-101, el 38-102 y el 38-201"* necesita unas 7 llamadas (`listar_salones`, 3 veces `contar_personas` y 3 veces `calcular_ocupacion`). El agente responde con lo que alcanzó a consultar y avisa que llegó al límite. Una herramienta que devuelva el conteo y la ocupación de todos los salones en una sola llamada lo resolvería.
- **Puede hacer llamadas de más.** En los casos de prueba consultó `listar_salones` aunque no hacía falta. No cambió la respuesta, pero consume llamadas del límite de 6.
- **Puede responder con Markdown aunque se le pide texto plano.** El prompt del sistema lo prohíbe, pero el modelo no siempre obedece; si pasa, el chat muestra los asteriscos.

## Precisión de la visión

- **El rol se equivoca alrededor de 1 de cada 11 veces** en las imágenes de prueba, que también vienen de internet. En salones reales puede ser peor.
- **El modelo aprendió de fotos de la web.** Los uniformes, los ángulos y los lugares pueden ser distintos a los de sus salones.
- **Se fija en lo que parece, no en lo que hace la persona.** Un estudiante de pie con chaqueta oscura puede salir como personal, y una persona limpiando con ropa de calle puede salir como estudiante.
- **No hay clase para profesores o expositores.** Salen como estudiante o como personal.
- **Personas muy tapadas o muy pequeñas.** Con fotos reducidas o personas casi ocultas se pierden detecciones. Usa fotos de buena resolución.
- **Algunas personas quedan como Indeterminado.** Se cuentan, pero sin rol. En el test, 9 de 111 recortes quedan por debajo del umbral de 0,60.
- **El conteo completo no se evaluó en fotos reales contadas a mano.** Las métricas son del clasificador sobre recortes.
- **El porcentaje de capacidad cuenta a todas las personas**, incluidas las de aseo y seguridad.

## Funcionamiento

- Se analiza una foto a la vez.
- La página solo admite JPG, PNG y WebP de hasta 15 MB. Las fotos HEIC de iPhone hay que convertirlas.
- Los salones están fijos en el código, en dos lugares que deben coincidir (`App.tsx` y `agente.py`).
- `pnpm build` genera la página, pero el reenvío a la API solo existe con `pnpm dev`.

## Seguridad y uso

- La API no tiene usuarios ni contraseñas. Está pensada para ejecutarse en un PC local.
- La clave del modelo de lenguaje va en `vision-service/.env`, que no se sube al repositorio. Si una clave se comparte por error, hay que crear una nueva en build.nvidia.com.
- Es un ejercicio de clase. El análisis legal de usar cámaras y reconocer roles en aulas reales no se aplicó en esta versión, así que no debe usarse con personas reales sin su autorización.
- El dataset viene de búsquedas en internet y no debe redistribuirse.
