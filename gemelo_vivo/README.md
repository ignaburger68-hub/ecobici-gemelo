# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 13:32 (hora de Ciudad de México).

## Último pronóstico: 20/12 13:32 a 14:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.01 | 0-6 |
| 008 Reforma - General Prim | 0 / 15 | 0.97 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 14 | 0.80 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.02 | 0.76 | 4-10 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.75 | 12-18 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.71 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.64 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 3 / 32 | 0.52 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (17/18) a 010 (0/25)
2. Llevar **5 bicis** de 048 (9/10) a 086 (0/13)
3. Llevar **13 bicis** de 117 (27/31) a 115 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2386 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
