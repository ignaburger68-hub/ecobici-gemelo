# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 12:21 (hora de Ciudad de México).

## Último pronóstico: 01/12 12:21 a 13:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 555 Ribera de San Cosme - Insurg | 2 / 33 | 0.94 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.87 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.87 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 25 | 0.86 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.85 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 1 / 10 | 0.83 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.82 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (15/15) a 555 (2/33)
2. Llevar **10 bicis** de 116 (16/20) a 010 (3/25)
3. Llevar **11 bicis** de 114 (17/21) a 270 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1035 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.060 |
| Persistencia 0/1 | 0.238 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
