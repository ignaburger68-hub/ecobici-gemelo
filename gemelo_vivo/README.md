# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 07:31 (hora de Ciudad de México).

## Último pronóstico: 19/12 07:31 a 08:31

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
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.98 | 6-10 |
| 098 Emilio Dondé-Av. Balderas | 26 / 26 | 0.00 | 0.98 | 23-26 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.97 | 24-30 |
| 010 Reforma - Ramírez | 1 / 22 | 0.70 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 10 | 0.51 | 0.01 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 22 | 0.42 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.38 | 24-30 |
| 041 Reforma - Av. de la Repúblic | 27 / 29 | 0.00 | 0.36 | 21-28 |
| 116 Londres-Roma | 3 / 21 | 0.35 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.33 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (31/31) a 010 (1/22)
2. Llevar **4 bicis** de 048 (10/10) a 116 (3/21)
3. Llevar **11 bicis** de 270 (27/30) a 112 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2290 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
