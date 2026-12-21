# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 10:40 (hora de Ciudad de México).

## Último pronóstico: 21/12 10:40 a 11:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.97 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.86 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 2 / 29 | 0.86 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.73 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.72 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.71 | 25-31 |
| 020 Reforma- Río Támesis | 3 / 19 | 0.60 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.41 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 7 / 26 | 0.40 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 6 / 29 | 0.38 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 098 (30/31) a 041 (1/32)
2. Llevar **13 bicis** de 117 (20/31) a 555 (2/29)
3. Llevar **10 bicis** de 107-108 (29/59) a 260 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2445 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
