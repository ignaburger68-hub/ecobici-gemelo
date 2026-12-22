# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 09:48 (hora de Ciudad de México).

## Último pronóstico: 22/12 09:48 a 10:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.91 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.83 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.82 | 0.00 | 0-4 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.80 | 18-23 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.79 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.63 | 4-9 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.48 | 26-31 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.43 | 24-30 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (14/14) a 041 (1/32)
2. Llevar **10 bicis** de 116 (22/23) a 086 (2/16)
3. Llevar **14 bicis** de 117 (27/30) a 555 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2512 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
