# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 08:13 (hora de Ciudad de México).

## Último pronóstico: 10/12 08:13 a 09:13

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
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.99 | 16-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-5 |
| 116 Londres-Roma | 0 / 8 | 0.64 | 0.95 | 8-8 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.85 | 12-15 |
| 119 Turín-Abraham González | 0 / 15 | 0.83 | 0.14 | 4-15 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.76 | 0.01 | 0-6 |
| 115 Roma-Dinamarca | 18 / 25 | 0.00 | 0.74 | 20-25 |
| 086 Sullivan-Insurgentes | 4 / 14 | 0.68 | 0.02 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 11 / 30 | 0.67 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 18 | 0.65 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 118 (17/18) a 041 (0/30)
2. Llevar **15 bicis** de 115 (18/25) a 555 (11/30)
3. Llevar **8 bicis** de 113 (9/15) a 012 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1663 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
