# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 19:50 (hora de Ciudad de México).

## Último pronóstico: 27/12 19:50 a 20:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.97** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.83 | 27-33 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.77 | 16-21 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.71 | 6-10 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.65 | 22-29 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.00 | 0.53 | 9-14 |
| 008 Reforma - General Prim | 2 / 16 | 0.49 | 0.00 | 1-9 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.45 | 18-23 |
| 026 Reforma - Versalles | 8 / 13 | 0.01 | 0.33 | 5-13 |
| 041 Reforma - Av. de la Repúblic | 13 / 21 | 0.01 | 0.30 | 9-20 |
| 115 Roma-Dinamarca | 3 / 24 | 0.28 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (32/33) a 115 (3/24)
2. Llevar **11 bicis** de 260 (19/21) a 031 (3/32)
3. Llevar **5 bicis** de 270 (27/29) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2909 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
