# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 18:07 (hora de Ciudad de México).

## Último pronóstico: 26/12 18:06 a 19:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.86 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 2 / 23 | 0.63 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 2 / 11 | 0.58 | 0.01 | 0-6 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.55 | 7-14 |
| 008 Reforma - General Prim | 2 / 17 | 0.54 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 6 / 23 | 0.48 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 27 | 0.43 | 0.00 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.43 | 22-29 |
| 031 Hamburgo - Insurgentes | 8 / 35 | 0.42 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (29/30) a 114 (2/23)
2. Llevar **6 bicis** de 113 (13/14) a 115 (2/23)
3. Llevar **8 bicis** de 020 (16/21) a 112 (6/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2831 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
