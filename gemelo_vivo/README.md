# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 09:15 (hora de Ciudad de México).

## Último pronóstico: 21/12 09:15 a 10:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.94 | 12-14 |
| 117 Londres-Nápoles | 26 / 31 | 0.00 | 0.83 | 28-31 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.65 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.65 | 15-19 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.61 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 18 | 0.59 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 117 (26/31) a 086 (0/16)
2. Llevar **10 bicis** de 113 (13/14) a 263 (0/29)
3. Llevar **11 bicis** de 026 (15/15) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2439 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
