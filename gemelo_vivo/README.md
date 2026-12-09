# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 12:42 (hora de Ciudad de México).

## Último pronóstico: 09/12 12:42 a 13:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.91 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 10 | 0.84 | 0.03 | 0-6 |
| 008 Reforma - General Prim | 2 / 15 | 0.60 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.57 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 8 / 11 | 0.01 | 0.49 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.42 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 3 / 18 | 0.40 | 0.01 | 1-10 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 22 | 0.39 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 256 (1/20)
2. Llevar **4 bicis** de 026 (8/11) a 263 (0/27)
3. Llevar **4 bicis** de 116 (14/18) a 086 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1610 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
