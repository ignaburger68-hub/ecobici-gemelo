# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 21:11 (hora de Ciudad de México).

## Último pronóstico: 14/12 21:11 a 22:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 1.00 | 28-29 |
| 020 Reforma- Río Támesis | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 048 Independencia - Azueta | 6 / 6 | 0.00 | 0.99 | 4-6 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 0.98 | 17-21 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.97 | 31-33 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.96 | 24-28 |
| 113 General Prim-Versalles | 0 / 14 | 0.96 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/33) a 115 (2/22)
2. Llevar **10 bicis** de 450 (30/30) a 113 (0/14)
3. Llevar **18 bicis** de 029 (27/28) a 117 (3/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1990 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.201 | 0.098 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
