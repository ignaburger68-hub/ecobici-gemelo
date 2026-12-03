# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 15:30 (hora de Ciudad de México).

## Último pronóstico: 03/12 15:30 a 16:30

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
| 107-108 Tolsa-Balderas | 3 / 3 | 0.95 | 1.00 | 0-3 |
| 003 Reforma - Insurgentes | 27 / 27 | 0.00 | 0.98 | 17-26 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.93 | 10-16 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.86 | 10-17 |
| 115 Roma-Dinamarca | 22 / 23 | 0.00 | 0.84 | 13-22 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 23 | 0.84 | 0.00 | 0-7 |
| 116 Londres-Roma | 15 / 16 | 0.01 | 0.73 | 8-16 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.67 | 0.00 | 2-11 |
| 048 Independencia - Azueta | 2 / 9 | 0.62 | 0.09 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (30/30) a 259 (1/23)
2. Llevar **10 bicis** de 086 (15/16) a 041 (7/30)
3. Llevar **9 bicis** de 260 (15/17) a 256 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1190 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.041 |
| Sin resincronizar | 0.228 | 0.089 |
| Persistencia | 0.232 | 0.071 |
| Persistencia 0/1 | 0.232 | 0.071 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
