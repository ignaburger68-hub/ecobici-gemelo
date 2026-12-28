# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 19:21 (hora de Ciudad de México).

## Último pronóstico: 27/12 19:21 a 20:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 12 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 26-33 |
| 031 Hamburgo - Insurgentes | 0 / 33 | 0.87 | 0.00 | 2-14 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.81 | 5-10 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.60 | 9-15 |
| 270 De la República-Ponciano Arr | 26 / 29 | 0.00 | 0.52 | 22-29 |
| 008 Reforma - General Prim | 2 / 16 | 0.44 | 0.01 | 1-10 |
| 041 Reforma - Av. de la Repúblic | 11 / 21 | 0.01 | 0.43 | 9-21 |
| 260 Av. Juárez-Balderas | 14 / 21 | 0.00 | 0.32 | 12-21 |
| 026 Reforma - Versalles | 7 / 13 | 0.02 | 0.28 | 5-13 |
| 113 General Prim-Versalles | 9 / 14 | 0.00 | 0.21 | 7-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 031 (0/33)
2. Llevar **4 bicis** de 048 (9/10) a 008 (2/16)
3. Llevar **6 bicis** de 086 (13/15) a 118 (6/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2907 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
