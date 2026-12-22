# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 08:22 (hora de Ciudad de México).

## Último pronóstico: 22/12 08:22 a 09:22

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
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.76 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.76 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.73 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.71 | 0.00 | 0-9 |
| 113 General Prim-Versalles | 7 / 14 | 0.00 | 0.51 | 8-14 |
| 116 Londres-Roma | 18 / 23 | 0.00 | 0.46 | 16-23 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.37 | 0.02 | 4-16 |
| 026 Reforma - Versalles | 9 / 15 | 0.00 | 0.34 | 8-15 |
| 085 Rosas Moreno - Sullivan | 5 / 14 | 0.30 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 113 (7/14) a 012 (0/14)
2. Llevar **8 bicis** de 116 (18/23) a 086 (2/16)
3. Llevar **8 bicis** de 118 (12/19) a 256 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2506 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
