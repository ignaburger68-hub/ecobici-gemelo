# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 07:31 (hora de Ciudad de México).

## Último pronóstico: 10/12 07:31 a 08:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 1.00 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.04 | 0.97 | 3-9 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.02 | 0.96 | 6-13 |
| 116 Londres-Roma | 0 / 8 | 0.93 | 0.91 | 8-8 |
| 119 Turín-Abraham González | 0 / 15 | 0.91 | 0.04 | 3-12 |
| 260 Av. Juárez-Balderas | 5 / 17 | 0.76 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.76 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.11 | 0.68 | 1-11 |
| 118 Liverpool-Dinamarca | 9 / 18 | 0.00 | 0.67 | 13-18 |
| 008 Reforma - General Prim | 1 / 17 | 0.58 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 118 (9/18) a 041 (0/29)
2. Llevar **6 bicis** de 012 (13/13) a 260 (5/17)
3. Llevar **3 bicis** de 048 (9/9) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1660 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.210 | 0.083 |
| Persistencia 0/1 | 0.210 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
