# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 06:07 (hora de Ciudad de México).

## Último pronóstico: 31/12 06:07 a 07:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.2 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.45 | 8-12 |
| 003 Reforma - Insurgentes | 26 / 27 | 0.00 | 0.39 | 24-27 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.37 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 26 | 0.25 | 0.00 | 3-12 |
| 256 Gómez Farías-Sadi Carnot | 20 / 22 | 0.00 | 0.22 | 15-21 |
| 113 General Prim-Versalles | 2 / 14 | 0.21 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 7 / 17 | 0.17 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.11 | 0.00 | 1-8 |
| 116 Londres-Roma | 3 / 21 | 0.10 | 0.00 | 1-6 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.09 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 085 (10/12) a 114 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3140 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
