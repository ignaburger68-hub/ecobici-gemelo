# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 14:35 (hora de Ciudad de México).

## Último pronóstico: 04/12 14:35 a 15:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 1.00 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 14 / 14 | 0.02 | 0.98 | 5-14 |
| 026 Reforma - Versalles | 12 / 12 | 0.03 | 0.97 | 4-12 |
| 116 Londres-Roma | 16 / 16 | 0.00 | 0.95 | 9-16 |
| 048 Independencia - Azueta | 1 / 8 | 0.85 | 0.06 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.63 | 22-29 |
| 031 Hamburgo - Insurgentes | 27 / 31 | 0.00 | 0.62 | 20-30 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.59 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.58 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 116 (16/16) a 256 (0/20)
2. Llevar **6 bicis** de 113 (14/14) a 263 (0/26)
3. Llevar **4 bicis** de 026 (12/12) a 048 (1/8)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1258 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
