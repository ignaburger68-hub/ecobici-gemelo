# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 15:23 (hora de Ciudad de México).

## Último pronóstico: 31/12 15:23 a 16:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 1 km/h · día hábil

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
| 010 Reforma - Ramírez | 1 / 25 | 0.82 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 21 | 0.81 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.77 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.65 | 0.01 | 0-7 |
| 113 General Prim-Versalles | 2 / 13 | 0.64 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 12 | 0.55 | 0.00 | 0-5 |
| 116 Londres-Roma | 4 / 22 | 0.50 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 4 / 22 | 0.49 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 3 / 20 | 0.42 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 555 (30/35) a 026 (0/13)
2. Llevar **12 bicis** de 107-108 (27/56) a 041 (2/27)
3. Llevar **11 bicis** de 003 (20/30) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3176 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
