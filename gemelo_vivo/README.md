# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 11:58 (hora de Ciudad de México).

## Último pronóstico: 05/12 11:58 a 12:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 11-15 |
| 008 Reforma - General Prim | 0 / 16 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.81 | 0.00 | 0-12 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.78 | 0.00 | 0-3 |
| 107-108 Tolsa-Balderas | 22 / 23 | 0.00 | 0.78 | 18-23 |
| 010 Reforma - Ramírez | 2 / 26 | 0.73 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.68 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.56 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.56 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 107-108 (22/23) a 041 (1/31)
2. Llevar **9 bicis** de 113 (15/15) a 010 (2/26)
3. Llevar **8 bicis** de 555 (29/34) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1319 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
