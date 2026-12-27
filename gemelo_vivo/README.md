# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 21:13 (hora de Ciudad de México).

## Último pronóstico: 26/12 21:13 a 22:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.0 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.87 | 30-34 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.82 | 21-23 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.25 | 10-14 |
| 010 Reforma - Ramírez | 3 / 26 | 0.24 | 0.00 | 1-7 |
| 008 Reforma - General Prim | 4 / 17 | 0.18 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.14 | 10-14 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.13 | 0.00 | 1-4 |
| 026 Reforma - Versalles | 9 / 14 | 0.00 | 0.13 | 6-13 |
| 048 Independencia - Azueta | 7 / 11 | 0.00 | 0.13 | 5-10 |
| 003 Reforma - Insurgentes | 4 / 29 | 0.12 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/34) a 010 (3/26)
2. Llevar **6 bicis** de 116 (22/23) a 008 (4/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2844 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
