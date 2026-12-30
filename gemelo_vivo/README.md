# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 12:46 (hora de Ciudad de México).

## Último pronóstico: 30/12 12:46 a 13:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 0 / 28 | 0.97 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.69 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.53 | 10-15 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.49 | 10-15 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.47 | 13-19 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.30 | 17-23 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.25 | 0.00 | 1-8 |
| 031 Hamburgo - Insurgentes | 30 / 37 | 0.00 | 0.15 | 27-36 |
| 085 Rosas Moreno - Sullivan | 10 / 15 | 0.00 | 0.14 | 8-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (13/15) a 119 (0/28)
2. Llevar **7 bicis** de 113 (12/15) a 086 (0/17)
3. Llevar **7 bicis** de 118 (16/19) a 256 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3094 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
