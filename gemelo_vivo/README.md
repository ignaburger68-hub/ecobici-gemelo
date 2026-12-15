# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 21:54 (hora de Ciudad de México).

## Último pronóstico: 14/12 21:54 a 22:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 555 Ribera de San Cosme - Insurg | 34 / 35 | 0.00 | 0.99 | 33-35 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.99 | 26-29 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 9-11 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.98 | 15-20 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.90 | 11-15 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (34/35) a 117 (4/30)
2. Llevar **18 bicis** de 098 (30/30) a 031 (8/34)
3. Llevar **13 bicis** de 256 (21/21) a 114 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1993 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.200 | 0.099 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
