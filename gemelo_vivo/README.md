# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 08:37 (hora de Ciudad de México).

## Último pronóstico: 22/12 08:36 a 09:36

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
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.84 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.79 | 0.00 | 0-4 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.72 | 18-23 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.71 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 12 / 15 | 0.00 | 0.68 | 10-15 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.59 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 7 / 14 | 0.00 | 0.47 | 8-14 |
| 118 Liverpool-Dinamarca | 14 / 19 | 0.00 | 0.46 | 13-19 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.44 | 5-11 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (21/23) a 256 (2/22)
2. Llevar **7 bicis** de 026 (12/15) a 012 (0/14)
3. Llevar **8 bicis** de 118 (14/19) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2507 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
