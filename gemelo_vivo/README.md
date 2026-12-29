# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 19:24 (hora de Ciudad de México).

## Último pronóstico: 28/12 19:24 a 20:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.90 | 22-32 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.85 | 25-29 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.72 | 0.01 | 1-7 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.66 | 10-15 |
| 010 Reforma - Ramírez | 2 / 26 | 0.65 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 27 / 30 | 0.00 | 0.56 | 22-30 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.52 | 9-16 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (19/19) a 010 (2/26)
2. Llevar **8 bicis** de 029 (33/33) a 085 (1/13)
3. Llevar **16 bicis** de 555 (32/33) a 107-108 (7/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2979 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
