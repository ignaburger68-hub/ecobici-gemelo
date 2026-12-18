# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 22:02 (hora de Ciudad de México).

## Último pronóstico: 17/12 22:02 a 23:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 32 / 32 | 0.00 | 1.00 | 30-32 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 12-14 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 28-33 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.97 | 19-23 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.95 | 29-30 |
| 026 Reforma - Versalles | 1 / 15 | 0.93 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.92 | 13-17 |
| 555 Ribera de San Cosme - Insurg | 29 / 35 | 0.00 | 0.80 | 30-35 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.78 | 25-27 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 041 (32/32) a 026 (1/15)
2. Llevar **12 bicis** de 086 (15/17) a 115 (1/25)
3. Llevar **16 bicis** de 555 (29/35) a 010 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2207 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.195 | 0.106 |
| Persistencia | 0.193 | 0.097 |
| Persistencia 0/1 | 0.193 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
