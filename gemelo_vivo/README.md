# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 21:24 (hora de Ciudad de México).

## Último pronóstico: 30/11 21:24 a 22:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.94 | 25-27 |
| 107-108 Tolsa-Balderas | 57 / 58 | 0.00 | 0.85 | 55-58 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.83 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.82 | 8-11 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.81 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 15 | 0.76 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 3 / 29 | 0.69 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.65 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 450 (30/30) a 115 (0/25)
2. Llevar **9 bicis** de 259 (26/27) a 085 (1/15)
3. Llevar **19 bicis** de 107-108 (57/58) a 117 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1002 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.237 | 0.083 |
| Persistencia | 0.239 | 0.059 |
| Persistencia 0/1 | 0.239 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
