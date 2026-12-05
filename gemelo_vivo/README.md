# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 12:26 (hora de Ciudad de México).

## Último pronóstico: 05/12 12:26 a 13:26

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
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.83 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.83 | 0.00 | 1-11 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.74 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 27 | 0.73 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.67 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.67 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (15/15) a 010 (0/26)
2. Llevar **13 bicis** de 107-108 (20/23) a 041 (1/31)
3. Llevar **9 bicis** de 116 (17/20) a 020 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1321 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
