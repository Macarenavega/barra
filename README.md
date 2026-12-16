# barra

Mi cuaderno de entreno. Una app web personal para registrar series entre serie y serie, con el móvil en una mano.

**Úsala aquí:** https://macarenavega.github.io/barra/

## Qué hace

- **Hoy:** la [rutina v5](Rutina_v5_Piernas_y_Calistenia.md). Maca: lunes Piernas A, martes Calistenia A, jueves Piernas B y viernes Calistenia B con kettlebell. Elias: piernas lunes y jueves, con las series, carga y descansos propios. Claudia mantiene su sesión independiente.
- **Argentina:** [rutina de tres semanas sin máquinas ni pesos](Rutina_v5_Argentina.md) para Maca, con cuatro sesiones, movilidad, progresión y registro de series propio integrado en Historial y Progreso.
- **Perfiles:** Maca, Elias y Claudia tienen series, notas e historial independientes en el mismo navegador. Los registros previos de Maca y Claudia se conservan.
- **Ejercicios:** las fichas del plan activo de cada persona; los ejercicios anteriores se conservan para consultar su progreso. La rutina v5 incluye un ciclo de cuatro semanas con descarga en la cuarta, y permite elegir el RDL bilateral o asistido para Maca.
- **Progreso:** la gráfica de la mejor serie de cada entreno; en los ejercicios con peso, sigue los kilos.
- **Historial:** los entrenos por semana, con notas breves.

Series por repeticiones, por tiempo (con cronómetro para la plancha) o en minutos, con peso en kg y esfuerzo del 1 al 10 opcionales.

## Cómo está hecha

Un solo `index.html`, sin dependencias ni servidor. Los datos se guardan en el navegador (`localStorage`). La primera vez carga las últimas marcas del mes 1 como punto de partida; se borran desde el final del Historial.

## Créditos

- Ilustraciones de ejercicios, personajes y logo clay: propios.
- Iconos 3D: [3dicons](https://3dicons.co) (CC0), recortados y teñidos.
- Tipografías: Fredoka y Nunito (Google Fonts).
