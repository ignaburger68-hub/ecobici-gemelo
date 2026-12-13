# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 09:40 (hora de Ciudad de México).

## Último pronóstico: 13/12 09:40 a 10:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 19 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.96 | 9-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.95 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.93 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.90 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.90 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 26 | 0.88 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 12 | 0.77 | 0.01 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.71 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 17 | 0.64 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (30/33) a 041 (1/27)
2. Llevar **14 bicis** de 259 (23/25) a 020 (0/19)
3. Llevar **8 bicis** de 113 (15/15) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1871 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
