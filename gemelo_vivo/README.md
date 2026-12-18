# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 00:23 (hora de Ciudad de México).

## Último pronóstico: 17/12 22:59 a 23:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 25 | 1.00 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 041 Reforma - Av. de la Repúblic | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 0.99 | 32-35 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.97 | 14-19 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.96 | 26-32 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.95 | 18-22 |
| 026 Reforma - Versalles | 1 / 15 | 0.67 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.65 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 20 / 22 | 0.00 | 0.47 | 17-22 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (35/35) a 115 (0/25)
2. Llevar **11 bicis** de 041 (30/30) a 026 (1/15)
3. Llevar **11 bicis** de 450 (30/30) a 008 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2215 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.192 | 0.097 |
| Persistencia 0/1 | 0.192 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
