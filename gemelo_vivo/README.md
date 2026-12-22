# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 13:23 (hora de Ciudad de México).

## Último pronóstico: 22/12 13:23 a 14:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.91 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.86 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.85 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.01 | 0.79 | 6-14 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.74 | 8-13 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.65 | 16-23 |
| 260 Av. Juárez-Balderas | 3 / 18 | 0.60 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.55 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.55 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (11/13) a 041 (1/32)
2. Llevar **12 bicis** de 116 (21/23) a 003 (1/30)
3. Llevar **6 bicis** de 012 (13/14) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2527 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
