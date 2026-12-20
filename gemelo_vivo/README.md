# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 06:35 (hora de Ciudad de México).

## Último pronóstico: 20/12 06:35 a 07:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.5 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 003 Reforma - Insurgentes | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.89 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.42 | 14-18 |
| 555 Ribera de San Cosme - Insurg | 29 / 33 | 0.00 | 0.41 | 27-33 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.27 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 24 | 0.10 | 0.00 | 1-5 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.10 | 0.00 | 1-5 |
| 256 Gómez Farías-Sadi Carnot | 5 / 23 | 0.04 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (31/31) a 086 (1/15)
2. Llevar **8 bicis** de 555 (29/33) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2358 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
