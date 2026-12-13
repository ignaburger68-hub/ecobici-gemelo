# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 13:29 (hora de Ciudad de México).

## Último pronóstico: 13/12 13:29 a 14:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.97** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 048 Independencia - Azueta | 8 / 8 | 0.07 | 0.98 | 2-8 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.97 | 12-19 |
| 003 Reforma - Insurgentes | 0 / 25 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 22 / 23 | 0.00 | 0.94 | 14-23 |
| 010 Reforma - Ramírez | 1 / 26 | 0.80 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.77 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.73 | 0.01 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 28 / 31 | 0.00 | 0.56 | 21-31 |
| 008 Reforma - General Prim | 2 / 16 | 0.46 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 041 (22/23) a 003 (0/25)
2. Llevar **14 bicis** de 029 (28/28) a 010 (1/26)
3. Llevar **8 bicis** de 260 (19/19) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1887 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
