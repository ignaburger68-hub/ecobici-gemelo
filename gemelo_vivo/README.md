# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 08:31 (hora de Ciudad de México).

## Último pronóstico: 20/12 08:31 a 09:31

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
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 13 | 0.71 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.65 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.61 | 21-30 |
| 010 Reforma - Ramírez | 3 / 26 | 0.44 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.35 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 5 / 15 | 0.16 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 5 / 24 | 0.16 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 270 (30/31) a 041 (0/29)
2. Llevar **13 bicis** de 107-108 (33/57) a 020 (0/20)
3. Llevar **7 bicis** de 029 (26/32) a 114 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2365 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
