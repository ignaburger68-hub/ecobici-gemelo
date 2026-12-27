# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 18:35 (hora de Ciudad de México).

## Último pronóstico: 26/12 18:35 a 19:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 13 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 1 / 24 | 0.75 | 0.00 | 0-9 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.62 | 9-14 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.61 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.57 | 0.00 | 1-12 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.55 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.53 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.49 | 9-14 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.38 | 13-21 |
| 020 Reforma- Río Támesis | 16 / 20 | 0.00 | 0.37 | 12-20 |
| 010 Reforma - Ramírez | 3 / 26 | 0.35 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (13/14) a 115 (1/24)
2. Llevar **8 bicis** de 020 (16/20) a 041 (3/29)
3. Llevar **8 bicis** de 260 (18/21) a 114 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2833 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
