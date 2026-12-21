# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 14:57 (hora de Ciudad de México).

## Último pronóstico: 21/12 14:57 a 15:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.01 | 0.97 | 5-12 |
| 114 Lucerna-Abraham González | 1 / 20 | 0.94 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 26 | 0.92 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 3 / 27 | 0.76 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 16 | 0.76 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 35 | 0.75 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 15 | 0.68 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.66 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 4 / 14 | 0.59 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 19 | 0.48 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (12/12) a 010 (1/26)
2. Llevar **11 bicis** de 029 (20/29) a 114 (1/20)
3. Llevar **12 bicis** de 117 (19/31) a 270 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2463 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
