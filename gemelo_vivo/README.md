# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 09:19 (hora de Ciudad de México).

## Último pronóstico: 22/12 09:19 a 10:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.96 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.95 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.90 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 24 | 0.70 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 26 / 30 | 0.00 | 0.64 | 24-30 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.64 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 11 | 0.01 | 0.50 | 6-11 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.42 | 16-23 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/13) a 086 (1/16)
2. Llevar **14 bicis** de 117 (26/30) a 256 (0/21)
3. Llevar **11 bicis** de 116 (20/23) a 041 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2510 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
