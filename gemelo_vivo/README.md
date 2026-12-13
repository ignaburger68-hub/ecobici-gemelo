# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 21:36 (hora de Ciudad de México).

## Último pronóstico: 12/12 21:36 a 22:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.75 | 18-22 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.64 | 7-10 |
| 115 Roma-Dinamarca | 1 / 25 | 0.63 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.39 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 14 | 0.36 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.33 | 0.00 | 1-8 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.09 | 19-22 |
| 010 Reforma - Ramírez | 5 / 26 | 0.05 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (15/15) a 115 (1/25)
2. Llevar **9 bicis** de 113 (15/15) a 041 (3/29)
3. Llevar **5 bicis** de 116 (21/22) a 026 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1850 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
