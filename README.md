# Supervisión ZUMA · v3.4 Experto

App de supervisión de obra de ZUMA Ingenieros para el proyecto «Creación del servicio de práctica deportiva y/o recreativa en complejo deportivo de centro poblado Huanchos» (CUI 2721153, Municipalidad Distrital de Paucarbamba). Se instala en el celular y en la tablet y funciona sin internet.

## Novedades de la versión 4.1

- **Expediente en pestañas de colores:** Contrato, Presupuesto, Reajuste, Mi supervisión, Observaciones y Documentos; cada pestaña dice lo que falta. En el celular la página pasa de unos 14 000 a unos 3 000 píxeles.
- **Presupuesto con barra de pesos:** cuánto pesa cada título en el costo directo, con su color.
- **«Qué atender» lleva a la pestaña exacta** (por ejemplo, a Observaciones).
- **Curva S:** la etiqueta «Hoy» va en una píldora y el aviso sin valorizaciones ya no se cruza con ella.

## Novedades de la versión 4.0

- **Toda la app a colores:** cada módulo tiene su color (barra superior, títulos, tablas, botones, cifras y menú).
- **Ayuda en cada módulo:** pasos con un ejemplo real; se puede dejar cerrada con «Entendido».
- **Términos con «?»:** valorización, reajuste, amortización, neto a pagar, incidencia, ampliación, f'c, ritmo necesario y más.
- **Nueva Guía de la app:** la ruta del supervisor (antes de empezar, cada día, cada semana, cada mes, al final), los módulos y un glosario con buscador.
- **Inicio renovado:** portada con el plazo transcurrido, avance programado frente al real y accesos a lo que hay que atender.
- **Valorizaciones por título:** botones con el avance de cada título para filtrar la tabla.
- **Gantt por especialidad:** cada barra con el color de su especialidad y la ruta crítica con borde rojo.

## Novedades de la v3.4

- Aviso de novedades a colores y «Plan de la semana a colores» en la portada del Lookahead.
- Pestaña «Plan diario» en segundo lugar; cada actividad se ve como barra de color con los sectores del día.
- «Repartir todo en tren»: llena los sectores un día por sector, sin domingos y evitando cruces mientras haya zonas libres.
- La app instalada pide siempre la versión más nueva y avisa cuando se instala una actualización.

## Novedades de la v3.3

- **Plan diario por sectores:** grilla de días con la semana, hoy en rojo y casillas de colores por sector; selector por día, «Repartir en tren» sin domingos, aviso de cruces de cuadrillas, mapa del día por sector y figura didáctica del tren de actividades.
- Sectores, tramos y colores editables; «Hoy por sector» en la portada y en el resumen de WhatsApp; hoja «Plan diario por sector» en Excel y sectores en el formato imprimible.

## Novedades de la v3.2

- **Lookahead rediseñado y más didáctico:** pestañas fijas con avisos, portada del día con avance «debía llevar / lleva», tarjetas con mini gráficos, línea de tiempo con días, domingos y hoy, guía paso a paso del método Last Planner, ayudas en cada pestaña, glosario y «Primeros pasos».
- **WhatsApp:** contactos guardados con botón directo y «Compartir en un grupo» (menú del teléfono); se elige qué secciones lleva el resumen.
- **Voz:** selector de voz en español, velocidad, reproductor con pausa, frase anterior y siguiente; instrucciones si el teléfono no tiene voz en español.
- La fecha de inicio del plazo se escribe dentro del lookahead.

## Novedades de la v3.1

- **Módulo Lookahead** (planificación a corto plazo, Last Planner): tablero del día, programación de 3 a 6 semanas por especialidad, análisis de restricciones, plan semanal con PPC y causas de no cumplimiento, avance real frente a lo programado con actividades atrasadas e hitos, acuerdos de reuniones (pasan al cuaderno con un toque) y reserva de grúa e izajes con aviso de cruces y de plan de izaje.
- **Resumen diario** que se escucha en voz alta y se envía por WhatsApp.
- Las actividades se traen del Gantt con sus restricciones típicas y el avance valorizado; formato imprimible del lookahead y hojas nuevas en el libro Excel.

## Novedades de la v3.0

- **Contraseña de la app** de 4 a 6 números (cifrada con PBKDF2 en el equipo), bloqueo automático configurable y huella o rostro donde el equipo lo permita.
- **Sincronización con el correo:** inicia sesión con el mismo correo en el celular y en la tablet; los datos y las fotos se actualizan solos, también sin internet (se envían al reconectar). Los cambios hechos a la vez en dos equipos se unen registro por registro.
- **Apariencia:** fondos Perla, Blanco, Arena, Azul ZUMA, Sol (alto contraste para obra), Grafito, Noche azul o según el teléfono. Navegación inferior en el celular.
- **Versiones guardadas:** copia automática diaria y antes de cada cambio importante, con restauración.
- **Plantillas de asientos**, accesos rápidos en Inicio, firma y CIP en valorizaciones e informes, libro completo en Excel (también sin internet).

## Módulos

1. **Valorizaciones:** metrados del mes con sustento, gastos generales, utilidad, reajuste con índices INEI, amortización de adelantos, IGV y neto a pagar.
2. **Cuaderno de obra:** asientos con fotos y plantillas, consultas con plazo de respuesta y cuaderno descargable.
3. **Plazo:** Gantt, curva S, atraso, ampliaciones, penalidad por mora.
4. **Lookahead:** programación a 3–6 semanas, restricciones, PPC semanal, hitos, acuerdos, grúa e izajes y resumen diario por WhatsApp y voz.
5. **Calidad:** concreto (criterio E.060), compactación, materiales, protocolos.
6. **Adicionales y deductivos.**
7. **Seguridad, salud y medio ambiente.**
8. **Informe mensual** automático.
9. **Recepción y liquidación.**

## Datos

- En el equipo: `localStorage` (`zuma-supervision-huanchos-v1`) e IndexedDB (`zuma-supervision`: fotos, versiones y estado de sincronización).
- En la nube (con sesión iniciada): Firestore `users/{uid}/supervision` (una sección por documento) y `users/{uid}/supfotos`. Usa el mismo proyecto de autenticación que las apps ZUMA; los datos de supervisión van aparte.

## Versiones nuevas

Cambia `VERSION` en `sw.js` al publicar. Cada `push` a `main` publica solo en GitHub Pages.
