# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 14:43 (hora de Ciudad de México).

## Último pronóstico: 20/12 14:43 a 15:43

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
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.98 | 10-16 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.98 | 29-36 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.97 | 0.00 | 0-9 |
| 048 Independencia - Azueta | 10 / 10 | 0.03 | 0.97 | 4-10 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.87 | 26-31 |
| 008 Reforma - General Prim | 1 / 15 | 0.80 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.71 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.63 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 15 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 031 (36/36) a 555 (0/32)
2. Llevar **9 bicis** de 260 (16/16) a 041 (4/28)
3. Llevar **9 bicis** de 118 (17/17) a 008 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2391 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
