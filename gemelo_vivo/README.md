# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 11:30 (hora de Ciudad de México).

## Último pronóstico: 09/12 11:30 a 12:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.90 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 10 | 0.87 | 0.01 | 0-5 |
| 119 Turín-Abraham González | 2 / 18 | 0.76 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.73 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.69 | 11-17 |
| 555 Ribera de San Cosme - Insurg | 26 / 28 | 0.00 | 0.53 | 17-27 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.48 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 8 / 11 | 0.02 | 0.39 | 4-11 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 118 (16/17) a 270 (1/28)
2. Llevar **10 bicis** de 555 (26/28) a 119 (2/18)
3. Llevar **6 bicis** de 116 (11/18) a 263 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1605 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
