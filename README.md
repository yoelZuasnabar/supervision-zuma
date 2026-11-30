# Supervisión ZUMA · v3.0 Experto

App de supervisión de obra de ZUMA Ingenieros para el proyecto «Creación del servicio de práctica deportiva y/o recreativa en complejo deportivo de centro poblado Huanchos» (CUI 2721153, Municipalidad Distrital de Paucarbamba). Se instala en el celular y en la tablet y funciona sin internet.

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
4. **Calidad:** concreto (criterio E.060), compactación, materiales, protocolos.
5. **Adicionales y deductivos.**
6. **Seguridad, salud y medio ambiente.**
7. **Informe mensual** automático.
8. **Recepción y liquidación.**

## Datos

- En el equipo: `localStorage` (`zuma-supervision-huanchos-v1`) e IndexedDB (`zuma-supervision`: fotos, versiones y estado de sincronización).
- En la nube (con sesión iniciada): Firestore `users/{uid}/supervision` (una sección por documento) y `users/{uid}/supfotos`. Usa el mismo proyecto de autenticación que las apps ZUMA; los datos de supervisión van aparte.

## Versiones nuevas

Cambia `VERSION` en `sw.js` al publicar. Cada `push` a `main` publica solo en GitHub Pages.
