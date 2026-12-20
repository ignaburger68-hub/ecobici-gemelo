# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 17:19 (hora de Ciudad de México).

## Último pronóstico: 20/12 17:19 a 18:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.98 | 12-18 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.97 | 27-33 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.80 | 4-9 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.76 | 26-31 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.39 | 13-17 |
| 026 Reforma - Versalles | 12 / 15 | 0.00 | 0.36 | 9-15 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.36 | 0.00 | 1-11 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.29 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.28 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 13 | 0.25 | 0.05 | 1-10 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/33) a 555 (4/32)
2. Llevar **9 bicis** de 260 (18/18) a 256 (5/22)
3. Llevar **15 bicis** de 117 (30/31) a 263 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2402 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
