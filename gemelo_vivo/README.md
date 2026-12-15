# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 21:39 (hora de Ciudad de México).

## Último pronóstico: 14/12 21:39 a 22:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.95** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 33-34 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 28-30 |
| 263 Sadi Carnot - Gómez Farias | 28 / 28 | 0.00 | 0.99 | 26-28 |
| 048 Independencia - Azueta | 5 / 5 | 0.02 | 0.99 | 3-5 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 10-13 |
| 113 General Prim-Versalles | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 0.98 | 18-21 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (34/34) a 115 (2/22)
2. Llevar **10 bicis** de 098 (30/30) a 113 (0/14)
3. Llevar **9 bicis** de 086 (14/14) a 008 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1992 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.201 | 0.099 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
