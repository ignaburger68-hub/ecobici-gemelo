# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 11:44 (hora de Ciudad de México).

## Último pronóstico: 22/12 11:43 a 12:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.06 | 0.98 | 2-9 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.97 | 9-14 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.81 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.80 | 27-31 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.61 | 7-13 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.56 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.51 | 9-14 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.38 | 0.00 | 0-5 |
| 116 Londres-Roma | 18 / 23 | 0.00 | 0.36 | 16-23 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 098 (30/31) a 256 (0/21)
2. Llevar **7 bicis** de 012 (14/14) a 041 (1/32)
3. Llevar **4 bicis** de 048 (9/9) a 086 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2520 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
