# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 16:01 (hora de Ciudad de México).

## Último pronóstico: 06/12 16:01 a 17:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.96 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.95 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 30 / 32 | 0.00 | 0.86 | 28-32 |
| 113 General Prim-Versalles | 1 / 15 | 0.80 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.74 | 15-21 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.74 | 5-11 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.74 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.64 | 24-30 |
| 115 Roma-Dinamarca | 2 / 24 | 0.58 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.53 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (30/32) a 113 (1/15)
2. Llevar **7 bicis** de 260 (19/21) a 085 (0/15)
3. Llevar **14 bicis** de 098 (28/30) a 003 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1408 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
