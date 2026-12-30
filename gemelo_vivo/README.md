# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 17:47 (hora de Ciudad de México).

## Último pronóstico: 30/12 17:47 a 18:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 0.98 | 27-31 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.94 | 11-16 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.73 | 6-11 |
| 115 Roma-Dinamarca | 2 / 23 | 0.66 | 0.00 | 1-9 |
| 112 Av. Morelos-Abraham González | 2 / 22 | 0.60 | 0.00 | 1-7 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.60 | 14-20 |
| 008 Reforma - General Prim | 2 / 15 | 0.53 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.46 | 0.00 | 1-11 |
| 026 Reforma - Versalles | 4 / 13 | 0.46 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 32 / 35 | 0.00 | 0.45 | 27-35 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (30/31) a 115 (2/23)
2. Llevar **10 bicis** de 086 (15/16) a 112 (2/22)
3. Llevar **9 bicis** de 260 (15/20) a 041 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3115 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
