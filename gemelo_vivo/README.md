# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 11:33 (hora de Ciudad de México).

## Último pronóstico: 10/12 11:33 a 12:33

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 20-23 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.98 | 27-30 |
| 010 Reforma - Ramírez | 26 / 26 | 0.00 | 0.98 | 21-26 |
| 048 Independencia - Azueta | 0 / 10 | 0.96 | 0.02 | 0-6 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.92 | 18-21 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.80 | 13-19 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.01 | 0.69 | 6-14 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (14/14) a 041 (0/31)
2. Llevar **6 bicis** de 114 (23/23) a 048 (0/10)
3. Llevar **14 bicis** de 116 (20/21) a 255 (6/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1677 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.084 |
| Persistencia 0/1 | 0.209 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
