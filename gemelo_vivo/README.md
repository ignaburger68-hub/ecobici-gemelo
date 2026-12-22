# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 09:34 (hora de Ciudad de México).

## Último pronóstico: 22/12 09:33 a 10:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.83 | 11-14 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.80 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.69 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.59 | 24-30 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.47 | 16-23 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.45 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.43 | 13-19 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.42 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/14) a 086 (0/16)
2. Llevar **15 bicis** de 117 (27/30) a 041 (2/32)
3. Llevar **8 bicis** de 116 (20/23) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2511 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.049 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
