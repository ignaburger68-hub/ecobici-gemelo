# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 12:46 (hora de Ciudad de México).

## Último pronóstico: 13/12 12:46 a 13:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.6 °C** · sin lluvia · viento 10 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 26 | 0.97 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 0 / 12 | 0.97 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.94 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 1 / 25 | 0.80 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 17 | 0.74 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 6 / 8 | 0.09 | 0.66 | 2-8 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.66 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.65 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.60 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (17/21) a 010 (0/26)
2. Llevar **6 bicis** de 260 (15/19) a 026 (0/12)
3. Llevar **12 bicis** de 555 (27/31) a 003 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1884 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
