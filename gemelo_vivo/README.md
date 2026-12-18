# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 07:14 (hora de Ciudad de México).

## Último pronóstico: 18/12 07:14 a 08:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.81 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 9 | 0.75 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.58 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.05 | 0.51 | 3-12 |
| 041 Reforma - Av. de la Repúblic | 8 / 30 | 0.34 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.33 | 0.00 | 0-9 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.25 | 17-27 |
| 116 Londres-Roma | 4 / 22 | 0.24 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 7 / 13 | 0.00 | 0.19 | 7-13 |
| 010 Reforma - Ramírez | 12 / 27 | 0.18 | 0.00 | 1-13 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (27/30) a 086 (3/15)
2. Llevar **4 bicis** de 113 (7/13) a 048 (1/9)
3. Llevar **13 bicis** de 098 (23/26) a 041 (8/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2217 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.192 | 0.097 |
| Persistencia 0/1 | 0.192 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
