# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 15:11 (hora de Ciudad de México).

## Último pronóstico: 20/12 15:11 a 16:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.98 | 12-16 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.98 | 30-35 |
| 008 Reforma - General Prim | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.97 | 6-10 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.71 | 26-31 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.69 | 27-31 |
| 270 De la República-Ponciano Arr | 25 / 29 | 0.00 | 0.67 | 23-29 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 031 (35/35) a 263 (0/27)
2. Llevar **10 bicis** de 118 (17/17) a 008 (0/15)
3. Llevar **8 bicis** de 260 (16/16) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2393 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
