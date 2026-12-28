# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 19:07 (hora de Ciudad de México).

## Último pronóstico: 27/12 19:07 a 20:07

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
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 27-33 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.68 | 23-29 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.67 | 9-15 |
| 041 Reforma - Av. de la Repúblic | 11 / 21 | 0.00 | 0.49 | 10-21 |
| 260 Av. Juárez-Balderas | 14 / 20 | 0.00 | 0.43 | 13-20 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.43 | 9-14 |
| 008 Reforma - General Prim | 2 / 16 | 0.42 | 0.01 | 1-11 |
| 026 Reforma - Versalles | 7 / 13 | 0.01 | 0.30 | 5-13 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (33/33) a 085 (0/11)
2. Llevar **5 bicis** de 048 (10/10) a 008 (2/16)
3. Llevar **7 bicis** de 041 (11/21) a 118 (6/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2906 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
