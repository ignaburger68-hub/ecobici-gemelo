# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 16:30 (hora de Ciudad de México).

## Último pronóstico: 05/12 16:30 a 17:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.96 | 12-20 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.89 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.84 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.82 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.82 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 13 | 0.79 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.78 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 1 / 32 | 0.76 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/20) a 010 (0/26)
2. Llevar **11 bicis** de 114 (18/23) a 041 (2/31)
3. Llevar **9 bicis** de 098 (21/30) a 112 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1338 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
