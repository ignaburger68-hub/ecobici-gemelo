# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 18:42 (hora de Ciudad de México).

## Último pronóstico: 18/12 18:42 a 19:42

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
| 029 Reforma - Bucareli | 29 / 31 | 0.00 | 1.00 | 29-31 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 19-20 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 1.00 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 29 / 32 | 0.00 | 1.00 | 30-32 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.99 | 9-10 |
| 114 Lucerna-Abraham González | 20 / 20 | 0.00 | 0.99 | 13-20 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.98 | 25-27 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.95 | 13-15 |
| 098 Emilio Dondé-Av. Balderas | 25 / 26 | 0.00 | 0.92 | 23-26 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 270 (30/30) a 255 (10/34)
2. Llevar **13 bicis** de 555 (29/32) a 115 (8/23)
3. Llevar **12 bicis** de 029 (29/31) a 117 (15/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2265 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
