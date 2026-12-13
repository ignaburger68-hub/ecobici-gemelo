# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 18:16 (hora de Ciudad de México).

## Último pronóstico: 12/12 18:15 a 19:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.96 | 9-14 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.85 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.84 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.83 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.81 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 3 / 22 | 0.81 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 25 | 0.64 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.61 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.59 | 6-14 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (14/14) a 041 (2/29)
2. Llevar **7 bicis** de 026 (13/14) a 112 (3/22)
3. Llevar **9 bicis** de 119 (21/26) a 020 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1836 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
