# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 10:26 (hora de Ciudad de México).

## Último pronóstico: 21/12 10:26 a 11:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.97 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.93 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.77 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.70 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 29 | 0.70 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.56 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 21 | 0.46 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 7 / 25 | 0.33 | 0.00 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.29 | 23-30 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 098 (28/31) a 041 (1/32)
2. Llevar **11 bicis** de 107-108 (29/59) a 086 (1/17)
3. Llevar **9 bicis** de 117 (18/31) a 260 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2444 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
