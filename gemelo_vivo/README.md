# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 19:58 (hora de Ciudad de México).

## Último pronóstico: 14/12 19:58 a 20:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 1 km/h · día hábil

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
| 041 Reforma - Av. de la Repúblic | 28 / 28 | 0.00 | 1.00 | 23-28 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 1.00 | 28-29 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 029 Reforma - Bucareli | 27 / 27 | 0.00 | 1.00 | 24-27 |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 1.00 | 26-27 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.99 | 29-32 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (33/33) a 107-108 (23/52)
2. Llevar **15 bicis** de 260 (19/19) a 114 (1/23)
3. Llevar **15 bicis** de 041 (28/28) a 031 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1985 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.201 | 0.098 |
| Persistencia | 0.201 | 0.089 |
| Persistencia 0/1 | 0.201 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
