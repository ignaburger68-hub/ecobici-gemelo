# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 16:35 (hora de Ciudad de México).

## Último pronóstico: 13/12 16:35 a 17:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.3 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 112 Av. Morelos-Abraham González | 21 / 21 | 0.00 | 0.98 | 17-21 |
| 041 Reforma - Av. de la Repúblic | 23 / 23 | 0.00 | 0.97 | 17-23 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.91 | 24-31 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.82 | 22-25 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.70 | 23-30 |
| 048 Independencia - Azueta | 6 / 8 | 0.04 | 0.62 | 3-8 |
| 450 Ramos Arizpe- Av México Teno | 29 / 31 | 0.00 | 0.59 | 24-31 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.40 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (28/28) a 255 (5/33)
2. Llevar **15 bicis** de 270 (30/31) a 107-108 (25/55)
3. Llevar **6 bicis** de 112 (21/21) a 085 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1900 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
