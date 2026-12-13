# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 12:31 (hora de Ciudad de México).

## Último pronóstico: 13/12 12:31 a 13:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.6 °C** · sin lluvia · viento 10 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.86 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 17 | 0.84 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.84 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 16 | 0.80 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 2 / 12 | 0.74 | 0.02 | 0-6 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.67 | 9-14 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.63 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.62 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (18/21) a 010 (2/26)
2. Llevar **8 bicis** de 113 (13/14) a 115 (0/25)
3. Llevar **13 bicis** de 555 (27/31) a 003 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1883 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
