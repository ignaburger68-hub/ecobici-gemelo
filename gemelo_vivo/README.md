# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 22:22 (hora de Ciudad de México).

## Último pronóstico: 14/12 22:22 a 23:22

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
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 28-29 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 003 Reforma - Insurgentes | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 6-9 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 1.00 | 28-29 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (34/34) a 117 (5/30)
2. Llevar **13 bicis** de 086 (14/14) a 114 (2/23)
3. Llevar **17 bicis** de 256 (21/21) a 031 (7/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1995 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
