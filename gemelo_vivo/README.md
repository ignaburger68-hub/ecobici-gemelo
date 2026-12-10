# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 13:27 (hora de Ciudad de México).

## Último pronóstico: 10/12 13:27 a 14:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 1.00 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 0 / 9 | 0.98 | 0.03 | 0-6 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 9-15 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.93 | 24-34 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.92 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 18 | 0.77 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 24 / 25 | 0.00 | 0.76 | 17-25 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (20/20) a 555 (0/31)
2. Llevar **9 bicis** de 012 (15/15) a 041 (1/31)
3. Llevar **9 bicis** de 026 (14/14) a 010 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1685 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
