# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 13:13 (hora de Ciudad de México).

## Último pronóstico: 10/12 13:13 a 14:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.97 | 10-14 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.94 | 0.00 | 0-4 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.94 | 12-20 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.94 | 11-19 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.92 | 21-30 |
| 048 Independencia - Azueta | 1 / 9 | 0.86 | 0.02 | 0-4 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.84 | 9-15 |
| 010 Reforma - Ramírez | 3 / 25 | 0.75 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 22 / 25 | 0.00 | 0.74 | 20-25 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 119 (22/25) a 555 (1/31)
2. Llevar **12 bicis** de 116 (20/20) a 041 (0/31)
3. Llevar **9 bicis** de 026 (14/14) a 010 (3/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1684 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.208 | 0.084 |
| Persistencia 0/1 | 0.208 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
