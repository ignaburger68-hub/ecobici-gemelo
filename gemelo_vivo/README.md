# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 15:02 (hora de Ciudad de México).

## Último pronóstico: 26/12 15:02 a 16:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.98 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 11-15 |
| 555 Ribera de San Cosme - Insurg | 34 / 35 | 0.00 | 0.81 | 28-35 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.72 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.59 | 5-11 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.54 | 0.00 | 1-7 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.54 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.50 | 14-21 |
| 008 Reforma - General Prim | 2 / 16 | 0.40 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (34/35) a 041 (0/30)
2. Llevar **8 bicis** de 012 (15/15) a 115 (0/24)
3. Llevar **9 bicis** de 260 (18/21) a 450 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2818 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
