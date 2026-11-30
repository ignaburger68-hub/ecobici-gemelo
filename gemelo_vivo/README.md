# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 08:21 (hora de Ciudad de México).

## Último pronóstico: 30/11 08:21 a 09:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 28 | 1.00 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.98 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 4 / 28 | 0.97 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 15 | 0.93 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 1 / 10 | 0.90 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 2 / 29 | 0.89 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 9 / 23 | 0.82 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 115 (17/21) a 555 (0/28)
2. Llevar **15 bicis** de 107-108 (37/58) a 450 (4/28)
3. Llevar **9 bicis** de 117 (9/27) a 086 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

947 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.058 |
| Persistencia 0/1 | 0.237 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
