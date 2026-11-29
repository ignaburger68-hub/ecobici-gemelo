# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 08:51 (hora de Ciudad de México).

## Último pronóstico: 29/11 08:51 a 09:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.88** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 27 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 1 / 34 | 0.88 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 23 | 0.87 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.81 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.78 | 0.00 | 0-2 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.46 | 20-27 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.40 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.34 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (30/33) a 041 (0/30)
2. Llevar **14 bicis** de 119 (27/28) a 020 (1/23)
3. Llevar **9 bicis** de 115 (20/23) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

878 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
