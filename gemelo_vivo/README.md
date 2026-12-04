# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 17:56 (hora de Ciudad de México).

## Último pronóstico: 04/12 17:56 a 18:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 1.00 | 18-19 |
| 031 Hamburgo - Insurgentes | 28 / 28 | 0.01 | 0.93 | 9-25 |
| 270 De la República-Ponciano Arr | 0 / 28 | 0.93 | 0.00 | 0-8 |
| 116 Londres-Roma | 15 / 16 | 0.01 | 0.93 | 9-16 |
| 107-108 Tolsa-Balderas | 19 / 22 | 0.00 | 0.85 | 17-22 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.84 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 6 / 9 | 0.01 | 0.73 | 5-9 |
| 113 General Prim-Versalles | 5 / 14 | 0.64 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 4 / 13 | 0.63 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (18/19) a 270 (0/28)
2. Llevar **16 bicis** de 029 (33/33) a 115 (5/25)
3. Llevar **9 bicis** de 107-108 (19/22) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1272 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.220 | 0.095 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
