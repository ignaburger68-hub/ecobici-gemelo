# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 16:49 (hora de Ciudad de México).

## Último pronóstico: 13/12 16:49 a 17:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.3 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 22-28 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.98 | 4-8 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.85 | 22-31 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.72 | 15-20 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.67 | 22-29 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.66 | 23-30 |
| 112 Av. Morelos-Abraham González | 19 / 21 | 0.00 | 0.64 | 16-21 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 25 | 0.00 | 0.62 | 21-25 |
| 260 Av. Juárez-Balderas | 15 / 17 | 0.00 | 0.61 | 11-17 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.47 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 029 (28/28) a 085 (2/14)
2. Llevar **11 bicis** de 270 (30/31) a 003 (5/26)
3. Llevar **5 bicis** de 048 (8/8) a 118 (3/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1901 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
