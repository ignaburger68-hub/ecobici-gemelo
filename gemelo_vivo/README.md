# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 21:01 (hora de Ciudad de México).

## Último pronóstico: 04/12 21:01 a 22:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 24 | 0.91 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.78 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.72 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 18 | 0.65 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.61 | 12-17 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.60 | 26-30 |
| 086 Sullivan-Insurgentes | 5 / 16 | 0.54 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 098 (28/30) a 115 (0/27)
2. Llevar **11 bicis** de 114 (16/17) a 010 (2/24)
3. Llevar **8 bicis** de 260 (16/20) a 026 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1285 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.221 | 0.079 |
| Persistencia 0/1 | 0.221 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
