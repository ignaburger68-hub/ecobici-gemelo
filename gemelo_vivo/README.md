# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 14:57 (hora de Ciudad de México).

## Último pronóstico: 20/12 14:57 a 15:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.98 | 31-36 |
| 048 Independencia - Azueta | 9 / 9 | 0.03 | 0.98 | 4-9 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.90 | 28-33 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.81 | 0.00 | 1-10 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.79 | 9-14 |
| 026 Reforma - Versalles | 1 / 15 | 0.71 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.71 | 26-31 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (36/36) a 555 (1/32)
2. Llevar **9 bicis** de 260 (15/15) a 263 (0/27)
3. Llevar **8 bicis** de 118 (17/17) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2392 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
