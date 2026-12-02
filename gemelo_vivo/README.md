# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 09:19 (hora de Ciudad de México).

## Último pronóstico: 02/12 09:19 a 10:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 14 | 1.00 | 0.00 | 0-1 |
| 270 De la República-Ponciano Arr | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 1 / 48 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 1.00 | 0.00 | 0-2 |
| 255 José Rosas Moreno-Guillermo  | 0 / 28 | 1.00 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-1 |
| 119 Turín-Abraham González | 1 / 21 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 0 / 16 | 0.99 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (14/14) a 086 (0/14)
2. Llevar **15 bicis** de 029 (20/31) a 555 (0/28)
3. Llevar **9 bicis** de 114 (10/19) a 107-108 (1/48)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1093 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
