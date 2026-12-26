# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 08:30 (hora de Ciudad de México).

## Último pronóstico: 26/12 08:30 a 09:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 1.00 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.97 | 16-22 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.83 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.72 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.65 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.44 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 3 / 10 | 0.40 | 0.01 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.38 | 7-14 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.37 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (22/22) a 041 (2/32)
2. Llevar **6 bicis** de 012 (12/14) a 256 (0/23)
3. Llevar **11 bicis** de 098 (17/30) a 020 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2791 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
