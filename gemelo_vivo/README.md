# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 15:30 (hora de Ciudad de México).

## Último pronóstico: 02/12 15:30 a 16:30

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 10-14 |
| 107-108 Tolsa-Balderas | 14 / 14 | 0.02 | 0.99 | 6-14 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.98 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 0 / 9 | 0.97 | 0.11 | 0-8 |
| 008 Reforma - General Prim | 0 / 12 | 0.97 | 0.01 | 1-7 |
| 119 Turín-Abraham González | 17 / 17 | 0.00 | 0.96 | 12-17 |
| 031 Hamburgo - Insurgentes | 27 / 29 | 0.00 | 0.92 | 23-29 |
| 114 Lucerna-Abraham González | 17 / 18 | 0.00 | 0.92 | 15-18 |
| 041 Reforma - Av. de la Repúblic | 26 / 27 | 0.00 | 0.84 | 21-27 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (14/14) a 118 (0/17)
2. Llevar **9 bicis** de 031 (27/29) a 008 (0/12)
3. Llevar **9 bicis** de 107-108 (14/14) a 115 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1119 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
