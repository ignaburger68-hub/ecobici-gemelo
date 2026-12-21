# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 15:40 (hora de Ciudad de México).

## Último pronóstico: 21/12 15:40 a 16:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.97 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.81 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 16 | 0.78 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 15 | 0.72 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.62 | 10-16 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.60 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 26 | 0.60 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.57 | 0.00 | 1-12 |
| 029 Reforma - Bucareli | 22 / 29 | 0.00 | 0.52 | 21-29 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 113 (12/12) a 085 (1/14)
2. Llevar **10 bicis** de 029 (22/29) a 008 (1/16)
3. Llevar **7 bicis** de 086 (12/16) a 026 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2466 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
