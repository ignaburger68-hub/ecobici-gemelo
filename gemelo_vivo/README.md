# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 14:53 (hora de Ciudad de México).

## Último pronóstico: 31/12 14:53 a 15:53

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
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 13 | 0.98 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 22 | 0.95 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.90 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 2 / 13 | 0.83 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 22 | 0.70 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.67 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 4 / 14 | 0.45 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 4 / 21 | 0.42 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 031 (29/34) a 026 (1/13)
2. Llevar **12 bicis** de 555 (26/35) a 115 (1/22)
3. Llevar **11 bicis** de 003 (20/29) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3174 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
