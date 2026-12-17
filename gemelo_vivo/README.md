# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 12:28 (hora de Ciudad de México).

## Último pronóstico: 17/12 12:27 a 13:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.01 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.98 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 26 | 0.80 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.79 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.75 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.74 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.73 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.66 | 26-33 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 256 (0/22)
2. Llevar **15 bicis** de 029 (33/34) a 010 (2/26)
3. Llevar **7 bicis** de 116 (17/20) a 012 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2167 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
