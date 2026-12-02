# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 15:45 (hora de Ciudad de México).

## Último pronóstico: 02/12 15:45 a 16:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 18 / 18 | 0.00 | 1.00 | 15-18 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 10-14 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 107-108 Tolsa-Balderas | 16 / 16 | 0.01 | 0.99 | 10-16 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.93 | 5-9 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.92 | 16-20 |
| 031 Hamburgo - Insurgentes | 26 / 29 | 0.00 | 0.90 | 24-29 |
| 086 Sullivan-Insurgentes | 11 / 14 | 0.00 | 0.89 | 10-14 |
| 026 Reforma - Versalles | 1 / 9 | 0.83 | 0.06 | 0-7 |
| 270 De la República-Ponciano Arr | 23 / 24 | 0.00 | 0.82 | 17-24 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (26/29) a 263 (3/26)
2. Llevar **12 bicis** de 114 (18/18) a 003 (6/27)
3. Llevar **8 bicis** de 113 (14/14) a 115 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1120 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.061 |
| Persistencia 0/1 | 0.241 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
