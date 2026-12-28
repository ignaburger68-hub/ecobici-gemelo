# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 09:08 (hora de Ciudad de México).

## Último pronóstico: 28/12 09:08 a 10:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.86 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 1 / 29 | 0.82 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.80 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.76 | 12-15 |
| 116 Londres-Roma | 2 / 21 | 0.43 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.36 | 26-31 |
| 259 Tómas Alva Edison-Ponciano A | 4 / 25 | 0.32 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 15 | 0.26 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 3 / 22 | 0.23 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/15) a 086 (1/17)
2. Llevar **12 bicis** de 098 (28/31) a 112 (0/23)
3. Llevar **12 bicis** de 117 (15/31) a 555 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2936 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
