# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 14:35 (hora de Ciudad de México).

## Último pronóstico: 27/12 14:35 a 15:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.97 | 25-28 |
| 041 Reforma - Av. de la Repúblic | 24 / 25 | 0.00 | 0.92 | 20-25 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.89 | 11-14 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.86 | 26-30 |
| 020 Reforma- Río Támesis | 15 / 17 | 0.00 | 0.77 | 13-17 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.74 | 12-16 |
| 450 Ramos Arizpe- Av México Teno | 27 / 30 | 0.00 | 0.71 | 25-30 |
| 048 Independencia - Azueta | 6 / 9 | 0.03 | 0.71 | 4-9 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 270 (27/28) a 263 (2/29)
2. Llevar **16 bicis** de 029 (33/33) a 107-108 (24/57)
3. Llevar **14 bicis** de 260 (21/21) a 255 (10/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2887 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
