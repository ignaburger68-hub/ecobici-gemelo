# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 22:36 (hora de Ciudad de México).

## Último pronóstico: 14/12 22:36 a 23:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.95** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 28-29 |
| 041 Reforma - Av. de la Repúblic | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 270 De la República-Ponciano Arr | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 15-18 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.99 | 26-29 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.97 | 30-33 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 450 (29/29) a 117 (1/28)
2. Llevar **15 bicis** de 041 (28/28) a 114 (2/23)
3. Llevar **11 bicis** de 086 (14/14) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1996 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.200 | 0.100 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
