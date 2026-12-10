# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 12:02 (hora de Ciudad de México).

## Último pronóstico: 10/12 12:02 a 13:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 21-23 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 1.00 | 10-14 |
| 010 Reforma - Ramírez | 26 / 26 | 0.00 | 0.98 | 21-26 |
| 048 Independencia - Azueta | 0 / 9 | 0.97 | 0.01 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.97 | 27-34 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.95 | 8-14 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.90 | 10-14 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.83 | 25-31 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.80 | 24-30 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.78 | 10-18 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 114 (23/23) a 048 (0/9)
2. Llevar **17 bicis** de 031 (34/34) a 041 (4/31)
3. Llevar **11 bicis** de 010 (26/26) a 555 (12/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1679 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
