# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 18:17 (hora de Ciudad de México).

## Último pronóstico: 20/12 18:17 a 19:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.97 | 11-18 |
| 048 Independencia - Azueta | 10 / 10 | 0.02 | 0.97 | 4-10 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.86 | 26-33 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.84 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.83 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.80 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.74 | 25-31 |
| 555 Ribera de San Cosme - Insurg | 5 / 31 | 0.35 | 0.00 | 0-11 |
| 113 General Prim-Versalles | 4 / 12 | 0.23 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (32/33) a 086 (0/12)
2. Llevar **8 bicis** de 260 (18/18) a 256 (1/22)
3. Llevar **5 bicis** de 048 (10/10) a 263 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2406 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
