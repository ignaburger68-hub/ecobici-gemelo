# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 17:21 (hora de Ciudad de México).

## Último pronóstico: 21/12 17:21 a 18:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 260 Av. Juárez-Balderas | 16 / 18 | 0.00 | 0.98 | 15-18 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.96 | 10-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.94 | 0.00 | 0-11 |
| 029 Reforma - Bucareli | 26 / 29 | 0.00 | 0.90 | 22-29 |
| 115 Roma-Dinamarca | 2 / 23 | 0.80 | 0.00 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.79 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.78 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.76 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (16/18) a 010 (0/26)
2. Llevar **12 bicis** de 086 (15/15) a 041 (0/31)
3. Llevar **14 bicis** de 029 (26/29) a 115 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2473 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
