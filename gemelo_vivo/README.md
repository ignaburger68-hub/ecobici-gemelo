# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 18:39 (hora de Ciudad de México).

## Último pronóstico: 27/12 18:38 a 19:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 12 km/h · día fin de semana

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.99 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 25-33 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 008 Reforma - General Prim | 2 / 16 | 0.53 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 5 / 34 | 0.46 | 0.00 | 2-11 |
| 041 Reforma - Av. de la Repúblic | 16 / 22 | 0.01 | 0.32 | 10-22 |
| 026 Reforma - Versalles | 11 / 14 | 0.01 | 0.26 | 6-14 |
| 555 Ribera de San Cosme - Insurg | 6 / 32 | 0.26 | 0.00 | 1-12 |
| 260 Av. Juárez-Balderas | 5 / 20 | 0.24 | 0.00 | 1-11 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.24 | 7-14 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 029 (33/33) a 085 (0/11)
2. Llevar **5 bicis** de 048 (10/10) a 031 (5/34)
3. Llevar **6 bicis** de 041 (16/22) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2904 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
