# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 22:38 (hora de Ciudad de México).

## Último pronóstico: 26/12 22:38 a 23:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.1 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.57 | 31-34 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.47 | 27-31 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.18 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.17 | 7-10 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.11 | 0.00 | 1-3 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.11 | 10-13 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.11 | 17-22 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.09 | 10-14 |
| 010 Reforma - Ramírez | 4 / 27 | 0.07 | 0.00 | 1-6 |
| 008 Reforma - General Prim | 4 / 17 | 0.06 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 098 (29/31) a 256 (3/22)
2. Llevar **6 bicis** de 029 (33/34) a 008 (4/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2850 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
