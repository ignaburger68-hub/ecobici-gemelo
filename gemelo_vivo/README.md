# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 17:42 (hora de Ciudad de México).

## Último pronóstico: 27/12 17:41 a 18:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 10 / 10 | 0.02 | 0.98 | 5-10 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.97 | 14-21 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.85 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 15 | 0.82 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.54 | 25-33 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.38 | 14-22 |
| 031 Hamburgo - Insurgentes | 6 / 34 | 0.37 | 0.00 | 0-9 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.25 | 7-14 |
| 115 Roma-Dinamarca | 5 / 24 | 0.21 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (21/21) a 256 (1/21)
2. Llevar **5 bicis** de 048 (10/10) a 008 (1/15)
3. Llevar **14 bicis** de 029 (31/33) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2900 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
