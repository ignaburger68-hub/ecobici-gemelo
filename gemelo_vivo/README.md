# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 07:13 (hora de Ciudad de México).

## Último pronóstico: 17/12 07:13 a 08:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.98 | 5-9 |
| 255 José Rosas Moreno-Guillermo  | 34 / 34 | 0.00 | 0.98 | 23-32 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.80 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.69 | 21-30 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.65 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 16 | 0.51 | 0.00 | 1-6 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.24 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 5 / 13 | 0.24 | 0.05 | 0-9 |
| 113 General Prim-Versalles | 5 / 12 | 0.01 | 0.22 | 5-12 |
| 118 Liverpool-Dinamarca | 6 / 18 | 0.00 | 0.20 | 9-18 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 255 (34/34) a 086 (2/15)
2. Llevar **5 bicis** de 048 (9/9) a 114 (1/19)
3. Llevar **10 bicis** de 270 (30/31) a 555 (20/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2145 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.198 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
