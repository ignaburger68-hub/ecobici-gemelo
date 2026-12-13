# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 13:15 (hora de Ciudad de México).

## Último pronóstico: 13/12 13:15 a 14:15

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
| 048 Independencia - Azueta | 8 / 8 | 0.07 | 0.98 | 2-8 |
| 026 Reforma - Versalles | 0 / 11 | 0.97 | 0.01 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.97 | 12-19 |
| 020 Reforma- Río Támesis | 0 / 16 | 0.96 | 0.01 | 0-8 |
| 010 Reforma - Ramírez | 0 / 25 | 0.96 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.86 | 0.01 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 0.83 | 23-31 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.79 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 15 | 0.67 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.65 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (19/19) a 010 (0/25)
2. Llevar **14 bicis** de 555 (30/31) a 003 (1/26)
3. Llevar **5 bicis** de 048 (8/8) a 026 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1886 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
