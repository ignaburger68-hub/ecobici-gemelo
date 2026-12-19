# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 18:28 (hora de Ciudad de México).

## Último pronóstico: 18/12 18:28 a 19:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 18-20 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 1.00 | 31-32 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 1.00 | 26-28 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.99 | 25-27 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.98 | 8-10 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.96 | 13-20 |
| 031 Hamburgo - Insurgentes | 32 / 32 | 0.00 | 0.93 | 24-32 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/32) a 255 (8/34)
2. Llevar **16 bicis** de 450 (27/28) a 263 (5/28)
3. Llevar **14 bicis** de 270 (30/30) a 117 (13/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2264 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
