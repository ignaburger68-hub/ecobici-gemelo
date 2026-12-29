# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 13:57 (hora de Ciudad de México).

## Último pronóstico: 29/12 13:57 a 14:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 0 / 34 | 0.97 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.85 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.83 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 36 / 37 | 0.00 | 0.80 | 31-37 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.72 | 25-31 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.71 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.68 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.66 | 22-29 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (36/37) a 270 (0/30)
2. Llevar **16 bicis** de 117 (30/31) a 041 (3/28)
3. Llevar **6 bicis** de 098 (28/29) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3028 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
