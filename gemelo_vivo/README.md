# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 11:53 (hora de Ciudad de México).

## Último pronóstico: 01/12 11:53 a 12:53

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
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.90 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.85 | 24-29 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (28/29) a 270 (0/30)
2. Llevar **7 bicis** de 118 (12/13) a 256 (0/21)
3. Llevar **16 bicis** de 031 (30/33) a 010 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1033 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.060 |
| Persistencia 0/1 | 0.237 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
