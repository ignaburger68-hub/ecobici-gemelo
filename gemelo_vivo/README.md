# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 06:38 (hora de Ciudad de México).

## Último pronóstico: 01/12 06:38 a 07:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-1 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.84 | 0.00 | 0-2 |
| 116 Londres-Roma | 1 / 20 | 0.70 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 28 | 0.60 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 31 / 33 | 0.00 | 0.50 | 26-32 |
| 008 Reforma - General Prim | 1 / 17 | 0.48 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 2 / 15 | 0.36 | 0.00 | 1-5 |
| 256 Gómez Farías-Sadi Carnot | 7 / 22 | 0.36 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 3 / 23 | 0.29 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (31/33) a 086 (4/16)
2. Llevar **16 bicis** de 450 (28/30) a 114 (0/22)
3. Llevar **4 bicis** de 085 (11/14) a 115 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1012 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.236 | 0.083 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
