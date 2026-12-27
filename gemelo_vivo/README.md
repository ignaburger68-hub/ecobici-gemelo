# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 20:16 (hora de Ciudad de México).

## Último pronóstico: 26/12 20:16 a 21:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.97** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.98 | 28-34 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 0 / 17 | 0.96 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 1 / 27 | 0.74 | 0.00 | 0-8 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.62 | 19-23 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.47 | 0.00 | 1-10 |
| 026 Reforma - Versalles | 10 / 14 | 0.00 | 0.43 | 7-14 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.42 | 0.00 | 1-12 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.25 | 26-31 |
| 115 Roma-Dinamarca | 4 / 24 | 0.22 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (34/34) a 008 (0/17)
2. Llevar **12 bicis** de 116 (21/23) a 010 (1/27)
3. Llevar **5 bicis** de 026 (10/14) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2840 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
