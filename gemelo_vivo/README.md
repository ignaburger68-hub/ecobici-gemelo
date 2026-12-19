# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 07:45 (hora de Ciudad de México).

## Último pronóstico: 19/12 07:45 a 08:45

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
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.98 | 5-10 |
| 041 Reforma - Av. de la Repúblic | 28 / 29 | 0.00 | 0.68 | 20-28 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.62 | 24-30 |
| 026 Reforma - Versalles | 1 / 12 | 0.58 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 10 | 0.54 | 0.01 | 0-5 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.48 | 13-17 |
| 116 Londres-Roma | 3 / 21 | 0.38 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.37 | 23-27 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.31 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.30 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 048 (10/10) a 026 (1/12)
2. Llevar **9 bicis** de 270 (28/30) a 116 (3/21)
3. Llevar **10 bicis** de 041 (28/29) a 112 (4/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2291 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
