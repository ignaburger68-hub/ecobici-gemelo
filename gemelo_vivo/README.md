# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 11:08 (hora de Ciudad de México).

## Último pronóstico: 21/12 11:08 a 12:08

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
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 0.82 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.75 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.74 | 28-31 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.60 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 4 / 26 | 0.57 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.44 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.44 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 29 | 0.41 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 5 / 29 | 0.30 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.28 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 098 (30/31) a 450 (1/28)
2. Llevar **13 bicis** de 117 (25/31) a 010 (4/26)
3. Llevar **6 bicis** de 098 (30/31) a 012 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2447 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
