# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 15:45 (hora de Ciudad de México).

## Último pronóstico: 03/12 15:45 a 16:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 10-16 |
| 107-108 Tolsa-Balderas | 7 / 7 | 0.44 | 0.98 | 1-7 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.98 | 0.00 | 1-9 |
| 116 Londres-Roma | 16 / 16 | 0.00 | 0.97 | 9-16 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.89 | 25-28 |
| 048 Independencia - Azueta | 7 / 8 | 0.17 | 0.74 | 1-8 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.70 | 7-13 |
| 115 Roma-Dinamarca | 20 / 23 | 0.00 | 0.69 | 13-23 |
| 026 Reforma - Versalles | 10 / 11 | 0.10 | 0.62 | 2-10 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (30/30) a 259 (0/23)
2. Llevar **8 bicis** de 086 (16/16) a 118 (5/16)
3. Llevar **8 bicis** de 116 (16/16) a 010 (7/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1191 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.227 | 0.089 |
| Persistencia | 0.232 | 0.071 |
| Persistencia 0/1 | 0.232 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
