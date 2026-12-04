# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 16:01 (hora de Ciudad de México).

## Último pronóstico: 04/12 16:00 a 17:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.97 | 26-33 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.83 | 11-17 |
| 119 Turín-Abraham González | 19 / 21 | 0.00 | 0.81 | 14-21 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.75 | 0.01 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 27 / 30 | 0.00 | 0.67 | 25-30 |
| 031 Hamburgo - Insurgentes | 29 / 31 | 0.00 | 0.66 | 20-30 |
| 116 Londres-Roma | 16 / 17 | 0.01 | 0.65 | 7-16 |
| 112 Av. Morelos-Abraham González | 16 / 20 | 0.00 | 0.61 | 12-20 |
| 255 José Rosas Moreno-Guillermo  | 1 / 26 | 0.57 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 4 / 28 | 0.51 | 0.00 | 1-12 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/33) a 041 (4/28)
2. Llevar **7 bicis** de 119 (19/21) a 085 (1/13)
3. Llevar **8 bicis** de 114 (16/17) a 555 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1264 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.094 |
| Persistencia | 0.222 | 0.078 |
| Persistencia 0/1 | 0.222 | 0.078 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
