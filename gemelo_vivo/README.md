# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 20:00 (hora de Ciudad de México).

## Último pronóstico: 26/12 20:00 a 21:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.98 | 27-34 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.77 | 28-31 |
| 008 Reforma - General Prim | 1 / 17 | 0.74 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.74 | 0.00 | 1-12 |
| 026 Reforma - Versalles | 11 / 14 | 0.00 | 0.60 | 8-14 |
| 115 Roma-Dinamarca | 2 / 24 | 0.53 | 0.00 | 1-10 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.31 | 17-23 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.31 | 9-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (34/34) a 041 (1/29)
2. Llevar **9 bicis** de 260 (21/21) a 008 (1/17)
3. Llevar **6 bicis** de 026 (11/14) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2839 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
