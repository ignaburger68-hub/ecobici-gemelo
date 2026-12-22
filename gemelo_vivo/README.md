# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 09:05 (hora de Ciudad de México).

## Último pronóstico: 22/12 09:05 a 10:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.93 | 11-14 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.86 | 18-23 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.81 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.71 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 23 / 30 | 0.00 | 0.63 | 24-30 |
| 048 Independencia - Azueta | 8 / 11 | 0.01 | 0.48 | 5-11 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.39 | 12-19 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.33 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/14) a 086 (0/16)
2. Llevar **12 bicis** de 116 (22/23) a 256 (0/21)
3. Llevar **12 bicis** de 117 (23/30) a 020 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2509 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
