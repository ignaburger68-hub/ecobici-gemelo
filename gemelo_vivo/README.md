# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 15:56 (hora de Ciudad de México).

## Último pronóstico: 21/12 15:55 a 16:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.97 | 8-12 |
| 008 Reforma - General Prim | 1 / 16 | 0.81 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.74 | 0.01 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.73 | 0.00 | 2-14 |
| 086 Sullivan-Insurgentes | 11 / 16 | 0.00 | 0.65 | 10-16 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.64 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 3 / 15 | 0.57 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 3 / 18 | 0.56 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 23 / 29 | 0.00 | 0.52 | 21-29 |
| 010 Reforma - Ramírez | 3 / 26 | 0.50 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (12/12) a 555 (2/30)
2. Llevar **7 bicis** de 086 (11/16) a 008 (1/16)
3. Llevar **9 bicis** de 029 (23/29) a 118 (3/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2467 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
