# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 10:37 (hora de Ciudad de México).

## Último pronóstico: 13/12 10:37 a 11:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.97 | 0.00 | 0-9 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.89 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 26 | 0.86 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 25 | 0.83 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.79 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 4 / 26 | 0.74 | 0.00 | 0-11 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.63 | 8-15 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (32/33) a 260 (0/18)
2. Llevar **7 bicis** de 113 (14/15) a 026 (0/13)
3. Llevar **11 bicis** de 114 (22/23) a 041 (4/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1875 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
