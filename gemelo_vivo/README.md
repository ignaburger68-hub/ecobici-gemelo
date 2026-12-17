# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 11:02 (hora de Ciudad de México).

## Último pronóstico: 17/12 11:02 a 12:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 18-22 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.95 | 26-34 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.87 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.85 | 28-31 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.81 | 27-30 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (20/20) a 270 (0/31)
2. Llevar **13 bicis** de 114 (22/22) a 041 (1/30)
3. Llevar **12 bicis** de 118 (19/19) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2161 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
