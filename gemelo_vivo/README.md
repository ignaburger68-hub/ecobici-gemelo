# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 19:09 (hora de Ciudad de México).

## Último pronóstico: 17/12 19:09 a 20:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 1.00 | 5-8 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 1.00 | 32-34 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.98 | 16-19 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.97 | 10-16 |
| 031 Hamburgo - Insurgentes | 30 / 31 | 0.00 | 0.93 | 22-31 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.90 | 21-25 |
| 118 Liverpool-Dinamarca | 3 / 16 | 0.63 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 107-108 (19/55)
2. Llevar **12 bicis** de 270 (29/29) a 118 (3/16)
3. Llevar **15 bicis** de 029 (33/34) a 098 (10/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2195 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
