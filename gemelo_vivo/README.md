# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 14:22 (hora de Ciudad de México).

## Último pronóstico: 05/12 14:21 a 15:21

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
| 020 Reforma- Río Támesis | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.93 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 26 | 0.91 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 10 | 0.88 | 0.01 | 0-5 |
| 026 Reforma - Versalles | 1 / 15 | 0.87 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.82 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.75 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.67 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 2 / 34 | 0.64 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.61 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (20/23) a 010 (1/26)
2. Llevar **11 bicis** de 555 (29/34) a 020 (0/21)
3. Llevar **10 bicis** de 098 (19/29) a 003 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1329 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
