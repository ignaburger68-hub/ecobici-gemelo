# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 20:59 (hora de Ciudad de México).

## Último pronóstico: 21/12 20:59 a 21:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.01 | 0.98 | 9-17 |
| 115 Roma-Dinamarca | 1 / 25 | 0.93 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.78 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 2 / 31 | 0.78 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.77 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 4 / 27 | 0.62 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.56 | 27-33 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.34 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 6 / 29 | 0.28 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 4 / 15 | 0.28 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (17/17) a 115 (1/25)
2. Llevar **15 bicis** de 029 (30/33) a 117 (2/31)
3. Llevar **12 bicis** de 041 (26/30) a 010 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2488 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
