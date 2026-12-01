# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 09:58 (hora de Ciudad de México).

## Último pronóstico: 01/12 09:58 a 10:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.0 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.98 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.90 | 14-17 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.86 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.85 | 25-32 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (16/17) a 086 (1/16)
2. Llevar **17 bicis** de 031 (31/32) a 270 (0/31)
3. Llevar **10 bicis** de 114 (17/21) a 259 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1025 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
