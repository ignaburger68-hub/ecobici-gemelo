# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 11:45 (hora de Ciudad de México).

## Último pronóstico: 17/12 11:45 a 12:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.97 | 27-34 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.92 | 17-20 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.90 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.90 | 22-29 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (19/20) a 010 (0/26)
2. Llevar **14 bicis** de 117 (29/30) a 256 (0/21)
3. Llevar **15 bicis** de 029 (34/34) a 270 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2164 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
