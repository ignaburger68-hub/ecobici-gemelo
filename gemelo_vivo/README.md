# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 10:38 (hora de Ciudad de México).

## Último pronóstico: 19/12 10:37 a 11:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.98 | 7-13 |
| 041 Reforma - Av. de la Repúblic | 27 / 29 | 0.00 | 0.79 | 20-29 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.69 | 24-31 |
| 098 Emilio Dondé-Av. Balderas | 25 / 27 | 0.00 | 0.67 | 23-27 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.64 | 7-11 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.53 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.51 | 9-15 |
| 031 Hamburgo - Insurgentes | 28 / 32 | 0.00 | 0.35 | 23-32 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 041 (27/29) a 112 (0/23)
2. Llevar **6 bicis** de 026 (13/13) a 086 (2/15)
3. Llevar **10 bicis** de 270 (29/31) a 010 (4/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2303 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
