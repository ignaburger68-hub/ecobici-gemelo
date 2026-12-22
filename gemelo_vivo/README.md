# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 07:54 (hora de Ciudad de México).

## Último pronóstico: 22/12 07:54 a 08:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 1 / 22 | 0.90 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 4 / 20 | 0.81 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.71 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 7 / 22 | 0.47 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.46 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 6 / 15 | 0.43 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.41 | 4-11 |
| 116 Londres-Roma | 16 / 23 | 0.00 | 0.39 | 15-23 |
| 113 General Prim-Versalles | 5 / 13 | 0.00 | 0.37 | 6-13 |
| 026 Reforma - Versalles | 9 / 15 | 0.00 | 0.34 | 8-15 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (16/23) a 020 (1/22)
2. Llevar **7 bicis** de 026 (9/15) a 260 (4/20)
3. Llevar **4 bicis** de 113 (5/13) a 086 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2504 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.186 | 0.095 |
| Persistencia 0/1 | 0.186 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
