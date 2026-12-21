# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 15:26 (hora de Ciudad de México).

## Último pronóstico: 21/12 15:26 a 16:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 6-12 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.97 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.88 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 1 / 15 | 0.86 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.86 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 25 | 0.58 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 16 | 0.57 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 23 / 29 | 0.00 | 0.52 | 22-29 |
| 117 Londres-Nápoles | 28 / 31 | 0.00 | 0.52 | 23-30 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.46 | 9-16 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (12/12) a 026 (1/15)
2. Llevar **13 bicis** de 029 (23/29) a 270 (1/27)
3. Llevar **7 bicis** de 117 (28/31) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2465 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
