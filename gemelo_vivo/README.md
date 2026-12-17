# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 13:10 (hora de Ciudad de México).

## Último pronóstico: 17/12 13:10 a 14:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 10-14 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 27 | 0.99 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.97 | 26-32 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.84 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.75 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.75 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (14/14) a 010 (0/27)
2. Llevar **15 bicis** de 029 (32/32) a 270 (0/31)
3. Llevar **12 bicis** de 119 (25/28) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2170 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
