# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 14:41 (hora de Ciudad de México).

## Último pronóstico: 13/12 14:41 a 15:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 048 Independencia - Azueta | 8 / 8 | 0.04 | 0.98 | 3-8 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.98 | 25-31 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.96 | 17-25 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.95 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.87 | 13-18 |
| 010 Reforma - Ramírez | 24 / 25 | 0.00 | 0.85 | 19-25 |
| 555 Ribera de San Cosme - Insurg | 26 / 30 | 0.00 | 0.51 | 20-30 |
| 003 Reforma - Insurgentes | 3 / 26 | 0.43 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (31/31) a 003 (3/26)
2. Llevar **8 bicis** de 029 (28/28) a 085 (0/14)
3. Llevar **12 bicis** de 041 (25/25) a 031 (5/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1892 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
