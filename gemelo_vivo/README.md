# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 14:23 (hora de Ciudad de México).

## Último pronóstico: 07/12 14:22 a 15:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.98 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 29 | 0.97 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.92 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.91 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.88 | 0.00 | 0-9 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.85 | 0.00 | 0-10 |
| 256 Gómez Farías-Sadi Carnot | 4 / 19 | 0.73 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.72 | 13-21 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 114 (21/22) a 048 (0/10)
2. Llevar **11 bicis** de 119 (18/25) a 270 (0/30)
3. Llevar **8 bicis** de 116 (18/22) a 263 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1473 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
