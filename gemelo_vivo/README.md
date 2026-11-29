# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 08:08 (hora de Ciudad de México).

## Último pronóstico: 29/11 08:08 a 09:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 0 km/h · día fin de semana

El clima multiplica los **retiros por 0.69** y las **devoluciones por 0.75** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 27 | 0.97 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 23 | 0.82 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 2 / 34 | 0.80 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.78 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.71 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.71 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.53 | 10-15 |
| 008 Reforma - General Prim | 1 / 17 | 0.47 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 15 | 0.46 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 20 / 23 | 0.00 | 0.30 | 17-23 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/15) a 029 (2/34)
2. Llevar **13 bicis** de 115 (20/23) a 041 (2/30)
3. Llevar **12 bicis** de 270 (27/32) a 020 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

875 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
