# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 18:11 (hora de Ciudad de México).

## Último pronóstico: 22/12 18:10 a 19:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 1.00 | 29-32 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 1.00 | 15-17 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.99 | 8-14 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.98 | 8-9 |
| 029 Reforma - Bucareli | 27 / 31 | 0.00 | 0.96 | 30-31 |
| 270 De la República-Ponciano Arr | 21 / 28 | 0.00 | 0.93 | 26-28 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.85 | 12-16 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.82 | 25-35 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.82 | 0.00 | 1-8 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 26 | 0.00 | 0.65 | 21-26 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/32) a 255 (1/33)
2. Llevar **16 bicis** de 260 (17/17) a 107-108 (13/55)
3. Llevar **12 bicis** de 029 (27/31) a 115 (5/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2547 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
