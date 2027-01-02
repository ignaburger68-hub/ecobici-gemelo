# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 19:14 (hora de Ciudad de México).

## Último pronóstico: 01/01 19:14 a 20:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.71 | 31-35 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.66 | 0.00 | 1-7 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.63 | 8-11 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.62 | 13-17 |
| 260 Av. Juárez-Balderas | 11 / 14 | 0.00 | 0.52 | 10-14 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.33 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.31 | 7-12 |
| 270 De la República-Ponciano Arr | 4 / 30 | 0.19 | 0.00 | 1-8 |
| 008 Reforma - General Prim | 8 / 11 | 0.00 | 0.17 | 6-11 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (15/17) a 010 (0/25)
2. Llevar **11 bicis** de 031 (34/35) a 041 (1/24)
3. Llevar **6 bicis** de 260 (11/14) a 255 (2/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3264 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.160 | 0.087 |
| Persistencia 0/1 | 0.160 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
