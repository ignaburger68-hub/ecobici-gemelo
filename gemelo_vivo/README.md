# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 16:10 (hora de Ciudad de México).

## Último pronóstico: 21/12 16:10 a 17:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 27 / 29 | 0.00 | 0.88 | 24-29 |
| 026 Reforma - Versalles | 1 / 15 | 0.85 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.84 | 13-16 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.79 | 8-12 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.74 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.71 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 16 | 0.67 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 26 | 0.67 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.52 | 0.00 | 3-16 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.52 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (13/16) a 026 (1/15)
2. Llevar **16 bicis** de 029 (27/29) a 041 (1/31)
3. Llevar **7 bicis** de 113 (11/12) a 118 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2468 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
