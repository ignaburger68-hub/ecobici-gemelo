# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 21:30 (hora de Ciudad de México).

## Último pronóstico: 05/12 21:30 a 22:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 35 / 35 | 0.00 | 1.00 | 33-35 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.64 | 0.00 | 1-8 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.57 | 17-21 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.48 | 27-31 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.30 | 7-11 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.19 | 25-30 |
| 008 Reforma - General Prim | 3 / 17 | 0.15 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 3 / 27 | 0.13 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.10 | 0.00 | 2-9 |
| 012 Río Lerma - Villalongín | 10 / 15 | 0.00 | 0.05 | 9-13 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (35/35) a 041 (1/31)
2. Llevar **9 bicis** de 260 (19/21) a 010 (3/27)
3. Llevar **5 bicis** de 117 (29/31) a 008 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1359 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
