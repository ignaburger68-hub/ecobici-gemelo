# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 14:07 (hora de Ciudad de México).

## Último pronóstico: 04/12 14:06 a 15:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 25-30 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.90 | 20-26 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.83 | 12-17 |
| 048 Independencia - Azueta | 7 / 8 | 0.17 | 0.76 | 1-8 |
| 555 Ribera de San Cosme - Insurg | 1 / 29 | 0.74 | 0.00 | 1-12 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.64 | 0.00 | 0-6 |
| 116 Londres-Roma | 14 / 17 | 0.00 | 0.63 | 10-17 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 041 (0/29)
2. Llevar **8 bicis** de 026 (12/12) a 256 (2/19)
3. Llevar **11 bicis** de 117 (25/26) a 555 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1256 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
