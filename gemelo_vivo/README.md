# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 18:57 (hora de Ciudad de México).

## Último pronóstico: 18/12 18:56 a 19:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 1.00 | 30-31 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 26 | 0.00 | 1.00 | 22-26 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 1.00 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 29 / 32 | 0.00 | 0.99 | 29-32 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 17-20 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.99 | 28-30 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.00 | 0.98 | 11-14 |
| 031 Hamburgo - Insurgentes | 31 / 31 | 0.00 | 0.97 | 24-31 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.97 | 13-20 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (31/31) a 255 (8/34)
2. Llevar **14 bicis** de 555 (29/32) a 115 (6/21)
3. Llevar **11 bicis** de 270 (27/30) a 118 (5/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2266 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
