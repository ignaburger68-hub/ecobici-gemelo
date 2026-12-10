# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 11:48 (hora de Ciudad de México).

## Último pronóstico: 10/12 11:47 a 12:47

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
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 1.00 | 23-29 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 19-23 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 010 Reforma - Ramírez | 25 / 26 | 0.00 | 0.86 | 20-26 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.82 | 12-19 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.78 | 27-35 |
| 048 Independencia - Azueta | 1 / 10 | 0.76 | 0.01 | 0-5 |
| 116 Londres-Roma | 16 / 20 | 0.00 | 0.65 | 15-20 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.52 | 23-31 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (29/29) a 041 (3/31)
2. Llevar **6 bicis** de 113 (13/13) a 048 (1/10)
3. Llevar **15 bicis** de 114 (23/23) a 255 (5/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1678 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.208 | 0.084 |
| Persistencia 0/1 | 0.208 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
