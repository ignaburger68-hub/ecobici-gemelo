# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 17:56 (hora de Ciudad de México).

## Último pronóstico: 22/12 17:56 a 18:56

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
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 1.00 | 16-17 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 31-32 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 6-9 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.95 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.93 | 13-16 |
| 270 De la República-Ponciano Arr | 19 / 28 | 0.00 | 0.88 | 26-28 |
| 031 Hamburgo - Insurgentes | 33 / 35 | 0.00 | 0.78 | 25-35 |
| 008 Reforma - General Prim | 11 / 14 | 0.01 | 0.56 | 7-14 |
| 119 Turín-Abraham González | 22 / 25 | 0.00 | 0.56 | 17-25 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 255 (0/33)
2. Llevar **17 bicis** de 260 (17/17) a 107-108 (6/55)
3. Llevar **18 bicis** de 029 (32/32) a 107-108 (6/55)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2546 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
