# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 09:26 (hora de Ciudad de México).

## Último pronóstico: 13/12 09:26 a 10:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.98 | 26-33 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.89 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.81 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.76 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.68 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 3 / 15 | 0.60 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (33/33) a 020 (0/19)
2. Llevar **9 bicis** de 113 (15/15) a 085 (0/14)
3. Llevar **14 bicis** de 270 (30/32) a 041 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1870 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
