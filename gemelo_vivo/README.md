# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 16:01 (hora de Ciudad de México).

## Último pronóstico: 09/12 16:01 a 17:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 27 | 1.00 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 1.00 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 8 | 0.99 | 0.02 | 0-4 |
| 008 Reforma - General Prim | 0 / 15 | 0.98 | 0.02 | 1-10 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.96 | 15-23 |
| 010 Reforma - Ramírez | 2 / 22 | 0.93 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 1 / 26 | 0.81 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 3 / 18 | 0.76 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 3 / 20 | 0.66 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (23/23) a 270 (0/27)
2. Llevar **14 bicis** de 107-108 (31/56) a 010 (2/22)
3. Llevar **8 bicis** de 107-108 (31/56) a 255 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1624 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
