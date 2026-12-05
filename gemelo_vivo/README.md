# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 11:29 (hora de Ciudad de México).

## Último pronóstico: 05/12 11:29 a 12:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 14 | 1.00 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.96 | 10-15 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.90 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.85 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.82 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.80 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.78 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.69 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 27 | 0.64 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (20/22) a 010 (0/26)
2. Llevar **9 bicis** de 113 (15/15) a 020 (1/20)
3. Llevar **12 bicis** de 555 (29/34) a 041 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1317 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
