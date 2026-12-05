# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 09:50 (hora de Ciudad de México).

## Último pronóstico: 05/12 09:50 a 10:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.89 | 0.00 | 0-9 |
| 119 Turín-Abraham González | 1 / 25 | 0.88 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.87 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 16 | 0.82 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 24 | 0.77 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.52 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 5 / 21 | 0.40 | 0.00 | 1-10 |
| 255 José Rosas Moreno-Guillermo  | 4 / 30 | 0.37 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 4 / 26 | 0.29 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (29/31) a 041 (1/31)
2. Llevar **12 bicis** de 555 (27/35) a 112 (0/21)
3. Llevar **10 bicis** de 107-108 (19/23) a 119 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1310 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
