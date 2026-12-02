# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 06:41 (hora de Ciudad de México).

## Último pronóstico: 02/12 06:41 a 07:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.0 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.99 | 26-29 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.97 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.85 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.72 | 0.00 | 0-5 |
| 116 Londres-Roma | 1 / 19 | 0.69 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.62 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 15 | 0.50 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 2 / 29 | 0.43 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 8 / 16 | 0.32 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 26 / 27 | 0.00 | 0.31 | 19-26 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (29/29) a 086 (3/15)
2. Llevar **12 bicis** de 259 (21/24) a 114 (1/19)
3. Llevar **9 bicis** de 029 (29/29) a 020 (1/19)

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
