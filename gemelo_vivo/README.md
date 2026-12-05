# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 13:53 (hora de Ciudad de México).

## Último pronóstico: 05/12 13:53 a 14:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.83 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 15 | 0.77 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 27 | 0.63 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.58 | 14-21 |
| 010 Reforma - Ramírez | 3 / 27 | 0.56 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 17 | 0.53 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.46 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 2 / 22 | 0.42 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (19/21) a 003 (0/30)
2. Llevar **9 bicis** de 116 (17/21) a 041 (1/31)
3. Llevar **7 bicis** de 555 (30/35) a 085 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1327 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
