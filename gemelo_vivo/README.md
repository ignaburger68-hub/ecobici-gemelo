# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 10:47 (hora de Ciudad de México).

## Último pronóstico: 09/12 10:47 a 11:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 11 / 11 | 0.00 | 0.98 | 5-11 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.92 | 12-17 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.87 | 20-27 |
| 086 Sullivan-Insurgentes | 1 / 10 | 0.77 | 0.02 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.64 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.61 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 13 | 0.00 | 0.59 | 7-13 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.58 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (16/17) a 450 (0/28)
2. Llevar **11 bicis** de 117 (27/28) a 256 (2/20)
3. Llevar **5 bicis** de 026 (11/11) a 086 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1602 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
