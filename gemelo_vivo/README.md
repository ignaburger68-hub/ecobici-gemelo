# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 13:25 (hora de Ciudad de México).

## Último pronóstico: 17/12 13:25 a 14:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.98 | 27-32 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.91 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 27 | 0.87 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.83 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.82 | 21-27 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.79 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.76 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (32/32) a 270 (1/31)
2. Llevar **15 bicis** de 119 (26/27) a 010 (1/27)
3. Llevar **9 bicis** de 114 (20/21) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2171 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
