# YovelApp: caso de estudio

Plataforma web de varios módulos para una comunidad religiosa (Kehilat Yovel, Bogotá): venta de entradas con plano de sillas en vivo, biblioteca con préstamos, ministerios con asistencia por QR y turnero de lecturas de la Torá. Una sola aplicación Laravel y una sola base MongoDB, en producción en `app.somosyovel.com`.

**Este repositorio es una vitrina.** El código fuente es privado. Aquí está lo que hace el sistema, cómo está construido, las decisiones detrás y unos fragmentos cortos de código. El acceso de lectura al código completo se da por solicitud, para un proceso de selección o una conversación comercial.

English version: [README.md](README.md)

![Catálogo de la biblioteca](screenshots/library-catalogue.png)

## Mi rol

Desarrollador líder (Jeisson Rincon, [@jalejor](https://github.com/jalejor)): arquitectura, backend, frontend, modelo de datos, despliegue, QA y operación. Cerca de 445 de los 499 commits son míos; un segundo desarrollador aportó en la primera versión.

## En cifras

| | |
|---|---|
| Periodo | febrero a noviembre de 2026 |
| Commits | 499 |
| Backend | 94.000 líneas de PHP (app, tests, config, rutas) |
| Frontend | 40.000 líneas de React, 98 páginas |
| Rutas | 311 |
| Pruebas automáticas | 1.735 PHPUnit, 170 Vitest y flujos de navegador en Playwright |
| Control de acceso | 17 roles, 38 acciones, 128 permisos, en 8 módulos |
| Idiomas | español e inglés, exigidos por una prueba |
| Costo de hosting | USD 0 (plan gratis, afinado para arranques en frío) |

## Módulos

| Módulo | Qué hace |
|---|---|
| **Compras (Pesaj)** | Plano de 810 sillas dibujado en canvas. El comprador elige sillas, llena los asistentes y paga en línea. Las sillas quedan apartadas mientras se paga. La compra pagada emite entradas en PDF con QR, que se leen en la puerta. Cupones, venta de mostrador, reportes de asistencia y recaudo en XLSX. |
| **Biblioteca (Pumbedita)** | Catálogo público, solicitudes de préstamo, renovaciones, multas por mora, reserva de salas de estudio, etiquetas QR para los libros, carné, carga masiva desde Excel. |
| **Ministerios** | Academias por edad, clases con asistencia por QR, acudientes que responden por sus hijos, perfiles de profesores y exponentes. |
| **Gabaim** | Turnero de lecturas de la Torá: quién lee qué y cuándo, sobre el calendario hebreo (Hebcal), con recordatorios por WhatsApp e importación desde la hoja de cálculo que ya usaba la comunidad. |
| **Cuentas** | Registro con aprobación, ingreso con Google, roles por módulo, bitácora de accesos, límite de intentos de ingreso. |
| **Legal** | Términos versionados y consentimiento registrado en ventas en línea y de mostrador. |

| Plano de sillas | Resumen de compras |
|---|---|
| ![Plano de sillas](screenshots/seat-map.png) | ![Resumen de compras](screenshots/ticketing-dashboard.png) |

| Escritorio de préstamos | Móvil |
|---|---|
| ![Escritorio de préstamos](screenshots/library-loans-desk.png) | <img src="screenshots/mobile-catalogue.png" width="260" alt="Catálogo en móvil"> |

Todas las capturas usan cuentas de QA y datos de demostración.

## Stack

- **Backend:** Laravel 12, PHP 8.3
- **Frontend:** React + Inertia.js, Vite, Tailwind CSS, react-konva para el plano
- **Base de datos:** solo MongoDB (documentos, sesiones y caché). Sin SQL.
- **Ejecución:** un solo contenedor (nginx + php-fpm), con Dockerfile fijado y endurecido
- **Pagos:** checkout de Bold con confirmación por webhook
- **Pruebas:** PHPUnit, Vitest + Testing Library, Playwright
- **Hosting:** Render, MongoDB Atlas, respaldo semanal de la base

## Lo más interesante de la ingeniería

El detalle está en [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (en inglés). En corto:

1. **Dos personas no pueden comprar la misma silla.** Cada apartado es un solo `findOneAndUpdate` atómico cuyo filtro repite la prueba de disponibilidad: quien pierde la carrera no recibe nada, en vez de leer un dato viejo. Los apartados vencen por fecha, sin tareas programadas.
2. **Nada pregunta "¿es admin?".** El código pregunta por un permiso como `books:write`. Los roles llevan a acciones y las acciones a permisos, y todo el catálogo vive en un JSON versionado que se sincroniza con la base en cada arranque. Un rol se puede renombrar o partir sin tocar un solo middleware.
3. **Despertar rápido en un host gratis.** El plan gratis duerme a los 15 minutos. El arranque calcula una huella del commit y de cada variable de entorno que el código puede leer, y se salta migraciones y sincronizaciones cuando nada cambió.
4. **Las traducciones no se pueden dañar.** Una prueba tumba la suite si una pantalla traducida tiene texto fijo o si una clave en español no tiene su inglés.
5. **Las pruebas se niegan a correr contra una base real.** La suite solo arranca si el nombre de la base termina en `_test`.
6. **QA por rol en producción.** Una suite de navegador recorre los flujos de cada rol, comprueba que las pantallas prohibidas redirigen y revisa el diseño en móvil de 390 px.

## Ver el código

El código no es abierto ni está publicado. Si me estás evaluando para un cargo, o te interesa el producto, abre un issue en este repositorio o escríbeme por mi perfil de GitHub y coordino el acceso de lectura o una demostración.

## Licencia

Copyright © 2026 Jeisson Rincon. Todos los derechos reservados. Ver [LICENSE](LICENSE).

El nombre y el logo de Kehilat Yovel pertenecen a su titular y aparecen aquí solo para identificar el proyecto.
