# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 13:39 (hora de Ciudad de México).

## Último pronóstico: 05/12 13:39 a 14:39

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
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.97 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.87 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 27 | 0.77 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.75 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 15 | 0.67 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.59 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 3 / 27 | 0.53 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.51 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (33/35) a 041 (0/31)
2. Llevar **7 bicis** de 107-108 (18/22) a 012 (0/13)
3. Llevar **10 bicis** de 114 (17/23) a 003 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1326 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
