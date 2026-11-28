# Migración de assets — MicroGames

## Dirección artística

- Pixel art clásico.
- Ambientación compartida de salas de clases.
- Solo paquetes completamente gratuitos (precio mínimo $0).
- No se aceptan recursos generados o asistidos por IA.
- Reutilizar personajes, mobiliario y objetos entre minijuegos.

## Selección activa: 10 microjuegos

1. No te duermas en clase
2. Copiar el pizarrón
3. Borra la pizarra
4. Calculadora en el certamen
5. Chat a escondidas
6. Firma la lista
7. Enviar tarea
8. Trabajo en grupo
9. Cargar el celular
10. El proyector

El carrusel y la rotación de partidas usan exclusivamente esta lista.

## Biblioteca compartida

Ruta: `Core/assets/classroom/`

- `classroom_props.svg`: atlas con personajes y objetos del paquete Sakura School, más dos iconos vectoriales propios.
- `classroom_bg.svg`: fondo vectorial común de aula.
- `teacher.svg`, `teacher_back.svg`, `student_f.svg`, `student_m.svg`: personajes de Sakura School (Reina se reutiliza como profesora y `teacher_back.svg` es su variante espejada).
- `eraser.svg`, `calculator.svg`, `clipboard.svg`, `notebook.svg`, `projector.svg`, `book.svg`, `pencil.svg`, `keyboard.svg`, `chair.svg`: objetos del paquete gratuito Sakura School.
- `phone.svg`, `phone_off.svg`, `phone_charging.svg`, `charger.svg`: iconos vectoriales originales para el minijuego de carga.
- `heart.svg`: icono de vida de la interfaz.
- `escritura_0.svg`, `escritura_1.svg`, `escritura_2.svg`: trazos de tiza originales para el minijuego de borrar.

## Cambios realizados

- Se limitó el carrusel y el mazo de partidas a los diez microjuegos seleccionados.
- Se reemplazaron los fondos de los diez juegos por el fondo común de aula.
- Se agregó `classroom_decor.tscn`, una composición compartida con pizarra, pupitres, sillas, estudiantes, proyector y útiles del paquete gratuito.
- Se sustituyeron los sprites de profesor en No te duermas, Copiar el pizarrón, Borra la pizarra, Calculadora en el certamen y Chat a escondidas.
- Se sustituyeron los recursos de borrador y escritura de Borra la pizarra.
- Se reemplazaron los memes del chat de Trabajo en grupo por objetos escolares del atlas.
- Se reemplazaron los recursos de pupitres, teléfono y cargador de Cargar el celular.
- Se reemplazó el botón de Enviar tarea por un sprite de portapapeles.
- Se sustituyeron los iconos del carrusel por regiones del atlas de assets compartidos.
- Se actualizó la zona de créditos y este inventario.

## Pendiente de validación

- Abrir y ejecutar el proyecto en Godot 4 para revisar importación SVG, orden de capas, escalas, colisiones y posiciones.
- Ajustar visualmente el profesor y los objetos en cada minijuego después de una prueba real.
- Revisar si quedan archivos de imagen antiguos sin referencias en las carpetas de los diez juegos y eliminarlos solo después de comprobar que no se usan.
- Revisar la fuente tipográfica y los assets de interfaz restantes; no se han cambiado los archivos de fuente.

## Licencias

Ver `CREDITS.md` para la página oficial, condiciones de uso y atribución de Glitch & Giggle Studios.
