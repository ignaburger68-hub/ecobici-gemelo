# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 20:55 (hora de Ciudad de México).

## Último pronóstico: 30/11 20:55 a 21:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.98 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 58 / 58 | 0.00 | 0.97 | 53-58 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.84 | 24-27 |
| 115 Roma-Dinamarca | 2 / 25 | 0.81 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.73 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.70 | 7-11 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.67 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 15 | 0.60 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.59 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (31/31) a 115 (2/25)
2. Llevar **17 bicis** de 107-108 (58/58) a 041 (0/32)
3. Llevar **7 bicis** de 259 (26/27) a 085 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1000 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.036 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.059 |
| Persistencia 0/1 | 0.240 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
