# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 15:16 (hora de Ciudad de México).

## Último pronóstico: 03/12 15:16 a 16:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 11-16 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 107-108 Tolsa-Balderas | 7 / 7 | 0.47 | 0.96 | 0-6 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.01 | 0.95 | 7-13 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.87 | 11-17 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.80 | 22-28 |
| 003 Reforma - Insurgentes | 27 / 28 | 0.00 | 0.79 | 21-28 |
| 116 Londres-Roma | 14 / 16 | 0.01 | 0.69 | 7-16 |
| 026 Reforma - Versalles | 10 / 11 | 0.15 | 0.68 | 1-10 |
| 115 Roma-Dinamarca | 21 / 23 | 0.00 | 0.68 | 15-23 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (16/16) a 259 (2/24)
2. Llevar **13 bicis** de 029 (30/30) a 041 (7/30)
3. Llevar **8 bicis** de 260 (16/17) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1189 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.228 | 0.089 |
| Persistencia | 0.233 | 0.071 |
| Persistencia 0/1 | 0.233 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
