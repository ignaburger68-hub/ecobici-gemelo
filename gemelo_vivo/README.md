# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 08:59 (hora de Ciudad de México).

## Último pronóstico: 20/12 08:59 a 09:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.5 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 1.00 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 20 | 1.00 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 24 | 0.62 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.47 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.41 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 3 / 13 | 0.34 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.32 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.23 | 17-28 |
| 010 Reforma - Ramírez | 5 / 26 | 0.22 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (27/30) a 041 (0/29)
2. Llevar **13 bicis** de 029 (26/32) a 020 (0/20)
3. Llevar **8 bicis** de 450 (23/28) a 114 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2367 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
