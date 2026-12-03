# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 12:52 (hora de Ciudad de México).

## Último pronóstico: 03/12 12:52 a 13:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 048 Independencia - Azueta | 0 / 6 | 0.98 | 0.24 | 0-5 |
| 107-108 Tolsa-Balderas | 10 / 10 | 0.05 | 0.97 | 3-10 |
| 114 Lucerna-Abraham González | 18 / 19 | 0.00 | 0.91 | 15-19 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.87 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.86 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.01 | 0.84 | 5-13 |
| 029 Reforma - Bucareli | 26 / 28 | 0.00 | 0.79 | 20-28 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.75 | 13-18 |
| 255 José Rosas Moreno-Guillermo  | 2 / 32 | 0.72 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (18/19) a 256 (2/21)
2. Llevar **8 bicis** de 026 (12/12) a 086 (1/17)
3. Llevar **12 bicis** de 029 (26/28) a 255 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1179 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.229 | 0.088 |
| Persistencia | 0.234 | 0.069 |
| Persistencia 0/1 | 0.234 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
