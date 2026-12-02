# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 06:27 (hora de Ciudad de México).

## Último pronóstico: 02/12 06:27 a 07:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**5.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.99 | 27-29 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.98 | 22-27 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.98 | 0.04 | 3-13 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.91 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.71 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 3 / 19 | 0.67 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 19 | 0.60 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 15 | 0.51 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.35 | 22-28 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (29/29) a 086 (1/15)
2. Llevar **9 bicis** de 263 (27/27) a 020 (0/19)
3. Llevar **13 bicis** de 450 (27/28) a 114 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1083 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.239 | 0.061 |
| Persistencia 0/1 | 0.239 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
