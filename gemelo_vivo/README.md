# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 09:57 (hora de Ciudad de México).

## Último pronóstico: 20/12 09:56 a 10:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.90 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.88 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.87 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.86 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.85 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.83 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 4 / 19 | 0.62 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 2 / 13 | 0.59 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 107-108 (30/58) a 041 (2/29)
2. Llevar **11 bicis** de 117 (18/31) a 555 (1/32)
3. Llevar **8 bicis** de 263 (17/28) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2371 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
