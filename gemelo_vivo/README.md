# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 18:10 (hora de Ciudad de México).

## Último pronóstico: 27/12 18:10 a 19:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 4 / 34 | 0.83 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.04 | 0.70 | 3-10 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.67 | 25-33 |
| 008 Reforma - General Prim | 2 / 16 | 0.59 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.50 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 4 / 24 | 0.41 | 0.00 | 0-9 |
| 041 Reforma - Av. de la Repúblic | 18 / 23 | 0.01 | 0.17 | 9-21 |
| 086 Sullivan-Insurgentes | 6 / 15 | 0.17 | 0.01 | 1-10 |
| 117 Londres-Nápoles | 6 / 31 | 0.17 | 0.00 | 1-10 |
| 026 Reforma - Versalles | 11 / 14 | 0.02 | 0.16 | 4-12 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (31/33) a 031 (4/34)
2. Llevar **4 bicis** de 048 (9/10) a 008 (2/16)
3. Llevar **6 bicis** de 041 (18/23) a 115 (4/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2902 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
