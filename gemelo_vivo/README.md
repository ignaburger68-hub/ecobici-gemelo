# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 21:08 (hora de Ciudad de México).

## Último pronóstico: 19/12 21:08 a 22:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.96 | 0.00 | 0-9 |
| 115 Roma-Dinamarca | 2 / 23 | 0.67 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 2 / 34 | 0.65 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.60 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.60 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.54 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 24 | 0.51 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 2 / 13 | 0.38 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 119 (23/29) a 041 (0/28)
2. Llevar **8 bicis** de 118 (14/17) a 086 (0/16)
3. Llevar **12 bicis** de 255 (23/34) a 031 (2/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2347 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
