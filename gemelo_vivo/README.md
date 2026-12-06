# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 22:13 (hora de Ciudad de México).

## Último pronóstico: 05/12 22:13 a 23:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 35 / 35 | 0.00 | 0.99 | 32-35 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.70 | 17-21 |
| 098 Emilio Dondé-Av. Balderas | 27 / 30 | 0.00 | 0.68 | 27-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.65 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.38 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.38 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 15 | 0.34 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.33 | 26-30 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.30 | 16-23 |
| 010 Reforma - Ramírez | 3 / 26 | 0.22 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (35/35) a 256 (1/20)
2. Llevar **12 bicis** de 098 (27/30) a 041 (2/31)
3. Llevar **6 bicis** de 260 (20/21) a 026 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1362 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
