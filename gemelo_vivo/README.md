# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 13:23 (hora de Ciudad de México).

## Último pronóstico: 05/12 13:23 a 14:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 27 | 0.83 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.82 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.78 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.55 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 2 / 32 | 0.54 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (32/34) a 041 (0/31)
2. Llevar **13 bicis** de 098 (21/30) a 010 (0/26)
3. Llevar **9 bicis** de 107-108 (19/23) a 003 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1325 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
