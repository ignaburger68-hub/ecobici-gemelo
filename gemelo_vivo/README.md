# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 20:23 (hora de Ciudad de México).

## Último pronóstico: 19/12 20:23 a 21:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.97** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.98 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 15 | 0.88 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.83 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 9 | 0.82 | 0.01 | 0-4 |
| 008 Reforma - General Prim | 2 / 16 | 0.82 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 18 | 0.79 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 3 / 23 | 0.72 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 4 / 33 | 0.71 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 119 (24/27) a 041 (0/26)
2. Llevar **14 bicis** de 450 (22/29) a 010 (0/23)
3. Llevar **9 bicis** de 255 (18/34) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2344 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
