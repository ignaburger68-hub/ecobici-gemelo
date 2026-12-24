# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 16:50 (hora de Ciudad de México).

## Último pronóstico: 24/12 16:50 a 17:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 0 / 36 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 26 | 0.91 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.81 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 28 / 30 | 0.00 | 0.73 | 25-30 |
| 115 Roma-Dinamarca | 3 / 24 | 0.71 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.71 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 22 | 0.67 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.65 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (13/13) a 031 (0/36)
2. Llevar **9 bicis** de 450 (28/30) a 026 (0/14)
3. Llevar **10 bicis** de 003 (22/26) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2684 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
