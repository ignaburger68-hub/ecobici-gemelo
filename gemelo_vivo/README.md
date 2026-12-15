# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 06:43 (hora de Ciudad de México).

## Último pronóstico: 15/12 06:43 a 07:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 24-30 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.79 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.79 | 27-32 |
| 086 Sullivan-Insurgentes | 3 / 12 | 0.64 | 0.02 | 0-8 |
| 048 Independencia - Azueta | 6 / 7 | 0.03 | 0.61 | 3-7 |
| 113 General Prim-Versalles | 1 / 14 | 0.61 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.59 | 9-14 |
| 010 Reforma - Ramírez | 17 / 24 | 0.00 | 0.52 | 14-23 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.51 | 8-16 |
| 256 Gómez Farías-Sadi Carnot | 17 / 20 | 0.00 | 0.43 | 12-20 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (31/32) a 114 (1/23)
2. Llevar **6 bicis** de 010 (17/24) a 086 (3/12)
3. Llevar **5 bicis** de 085 (12/14) a 113 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2001 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
