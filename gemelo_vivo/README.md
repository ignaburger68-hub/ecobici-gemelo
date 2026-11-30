# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 20:58 (hora de Ciudad de México).

## Último pronóstico: 29/11 20:58 a 21:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 11-14 |
| 115 Roma-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 24 | 0.77 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 17 | 0.64 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 5 / 25 | 0.27 | 0.00 | 0-10 |
| 026 Reforma - Versalles | 10 / 13 | 0.01 | 0.24 | 6-12 |
| 031 Hamburgo - Insurgentes | 5 / 30 | 0.19 | 0.00 | 1-8 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.15 | 0.00 | 1-8 |
| 260 Av. Juárez-Balderas | 12 / 17 | 0.00 | 0.09 | 8-15 |
| 256 Gómez Farías-Sadi Carnot | 4 / 19 | 0.06 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/14) a 115 (0/19)
2. Llevar **11 bicis** de 107-108 (31/58) a 010 (1/24)
3. Llevar **8 bicis** de 259 (16/22) a 008 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

929 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
