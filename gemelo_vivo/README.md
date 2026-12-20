# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 20:39 (hora de Ciudad de México).

## Último pronóstico: 19/12 20:39 a 21:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.95 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 1 / 15 | 0.84 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 1 / 17 | 0.84 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 1 / 10 | 0.82 | 0.01 | 0-5 |
| 008 Reforma - General Prim | 2 / 15 | 0.79 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 3 / 33 | 0.65 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 3 / 23 | 0.63 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 4 / 29 | 0.58 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 119 (25/29) a 041 (1/28)
2. Llevar **12 bicis** de 450 (20/29) a 010 (0/22)
3. Llevar **9 bicis** de 263 (16/29) a 086 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2345 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
