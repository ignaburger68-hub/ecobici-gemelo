# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 09:14 (hora de Ciudad de México).

## Último pronóstico: 20/12 09:14 a 10:14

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
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.92 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 24 | 0.81 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.66 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.58 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 2 / 13 | 0.58 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.50 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.39 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.34 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 4 / 15 | 0.23 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (27/32) a 041 (0/29)
2. Llevar **11 bicis** de 450 (23/27) a 020 (1/19)
3. Llevar **9 bicis** de 270 (24/29) a 115 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2368 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
