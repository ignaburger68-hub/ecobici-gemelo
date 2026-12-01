# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 18:04 (hora de Ciudad de México).

## Último pronóstico: 30/11 18:04 a 19:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 11 | 1.00 | 0.01 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 0 / 32 | 0.98 | 0.00 | 2-12 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.93 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.87 | 0.00 | 1-9 |
| 008 Reforma - General Prim | 6 / 16 | 0.79 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 24 | 0.73 | 0.00 | 2-11 |
| 020 Reforma- Río Támesis | 5 / 17 | 0.71 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 107-108 (46/56) a 117 (0/28)
2. Llevar **9 bicis** de 260 (11/18) a 026 (0/11)
3. Llevar **9 bicis** de 116 (20/21) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

988 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
