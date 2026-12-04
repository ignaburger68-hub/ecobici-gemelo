# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 21:17 (hora de Ciudad de México).

## Último pronóstico: 03/12 21:17 a 22:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 010 Reforma - Ramírez | 1 / 23 | 0.98 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 0.97 | 24-29 |
| 107-108 Tolsa-Balderas | 7 / 7 | 0.07 | 0.97 | 2-7 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.92 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.88 | 27-30 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.85 | 25-31 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.71 | 14-20 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.68 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.68 | 22-30 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 041 (29/29) a 010 (1/23)
2. Llevar **10 bicis** de 029 (31/32) a 086 (1/15)
3. Llevar **8 bicis** de 450 (29/30) a 012 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1214 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.043 |
| Sin resincronizar | 0.224 | 0.091 |
| Persistencia | 0.228 | 0.076 |
| Persistencia 0/1 | 0.228 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
