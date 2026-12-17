# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 11:16 (hora de Ciudad de México).

## Último pronóstico: 17/12 11:16 a 12:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.99 | 19-22 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.96 | 28-34 |
| 010 Reforma - Ramírez | 1 / 26 | 0.88 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 26 / 28 | 0.00 | 0.85 | 24-28 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.85 | 15-19 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.84 | 14-19 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.77 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.76 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (22/22) a 010 (1/26)
2. Llevar **15 bicis** de 117 (26/28) a 003 (0/29)
3. Llevar **7 bicis** de 116 (18/19) a 012 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2162 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
