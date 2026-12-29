# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 10:08 (hora de Ciudad de México).

## Último pronóstico: 29/12 10:08 a 11:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 34 / 36 | 0.00 | 0.63 | 31-36 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.54 | 25-30 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.49 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 25 | 0.46 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 3 / 21 | 0.43 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.33 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.31 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.28 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 5 / 32 | 0.23 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 4 / 17 | 0.16 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (34/36) a 260 (3/21)
2. Llevar **10 bicis** de 098 (29/30) a 010 (3/25)
3. Llevar **11 bicis** de 117 (24/30) a 450 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3012 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
