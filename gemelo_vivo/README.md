# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 17:21 (hora de Ciudad de México).

## Último pronóstico: 30/11 17:21 a 18:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.01 | 0.99 | 7-15 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.97 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.96 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 3 / 22 | 0.93 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 1 / 26 | 0.91 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 11 / 20 | 0.00 | 0.90 | 17-20 |
| 026 Reforma - Versalles | 1 / 11 | 0.87 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (11/20) a 117 (0/29)
2. Llevar **13 bicis** de 086 (16/16) a 115 (3/22)
3. Llevar **8 bicis** de 048 (10/10) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

985 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.239 | 0.057 |
| Persistencia 0/1 | 0.239 | 0.057 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
