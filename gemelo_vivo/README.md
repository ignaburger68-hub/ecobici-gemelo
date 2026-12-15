# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 10:45 (hora de Ciudad de México).

## Último pronóstico: 15/12 10:45 a 11:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 0.99 | 25-29 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.98 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.98 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.85 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.82 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.80 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 18 / 19 | 0.00 | 0.78 | 16-19 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (29/29) a 041 (0/28)
2. Llevar **8 bicis** de 113 (13/13) a 260 (0/21)
3. Llevar **10 bicis** de 118 (16/18) a 270 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2017 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.198 | 0.091 |
| Persistencia 0/1 | 0.198 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
