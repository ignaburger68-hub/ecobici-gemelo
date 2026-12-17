# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 11:31 (hora de Ciudad de México).

## Último pronóstico: 17/12 11:30 a 12:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 13-19 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.98 | 18-22 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.97 | 10-14 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.97 | 28-34 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.91 | 16-20 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.90 | 27-30 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.82 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (29/30) a 010 (0/26)
2. Llevar **13 bicis** de 116 (19/20) a 003 (0/29)
3. Llevar **10 bicis** de 118 (19/19) a 270 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2163 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
