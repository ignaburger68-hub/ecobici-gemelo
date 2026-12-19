# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 08:14 (hora de Ciudad de México).

## Último pronóstico: 19/12 08:13 a 09:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.7 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.02 | 0.96 | 4-10 |
| 107-108 Tolsa-Balderas | 1 / 59 | 0.82 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.75 | 23-30 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.68 | 13-17 |
| 116 Londres-Roma | 2 / 21 | 0.61 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.42 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.37 | 22-27 |
| 026 Reforma - Versalles | 3 / 12 | 0.36 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 9 / 29 | 0.31 | 0.00 | 0-9 |
| 113 General Prim-Versalles | 3 / 10 | 0.27 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (29/30) a 107-108 (1/59)
2. Llevar **9 bicis** de 118 (16/17) a 116 (2/21)
3. Llevar **4 bicis** de 048 (10/10) a 112 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2293 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
