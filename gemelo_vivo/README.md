# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 21:37 (hora de Ciudad de México).

## Último pronóstico: 10/12 21:37 a 22:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.98 | 26-29 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.00 | 0.97 | 8-13 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.73 | 15-20 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.72 | 23-26 |
| 010 Reforma - Ramírez | 3 / 26 | 0.72 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.68 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 25 / 26 | 0.00 | 0.68 | 22-26 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.66 | 26-33 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (31/31) a 031 (4/33)
2. Llevar **12 bicis** de 260 (21/21) a 010 (3/26)
3. Llevar **7 bicis** de 086 (13/13) a 118 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1719 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.095 |
| Persistencia | 0.206 | 0.086 |
| Persistencia 0/1 | 0.206 | 0.086 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
