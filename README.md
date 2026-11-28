# RK4CircuitoRLC

## Descripción
Este programa resuelve numéricamente la respuesta libre de un circuito RLC serie mediante el método de Runge-Kutta de cuarto orden (RK4) en forma vectorial.

Se utiliza el sistema:
- y1' = y2
- y2' = -y1 - 0.4y2
Condiciones iniciales: y1(0) = 1.0 y y2(0) = 0.0.

## Requisitos
- Java JDK instalado.
- Terminal o consola de comandos.
  
## Clonar el repositorio
Sustituye USUARIO por tu nombre de usuario de GitHub y REPOSITORIO por el nombre que le asignes al repositorio:
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO

Compilar: javac ClaseRK4CircuitoRLC.java
Ejecutar: java ClaseRK4CircuitoRLC

## Ejemplo de resultado en consola

n	t_n	 y1(Carga)	 y2(Corr)	 qExacta		 Error
---------------------------------------------------------------
0	 0.00	 1.000000	 0.000000	 1.000000	 0.00000000
1	 0.20	 0.980589	 -0.190929	 0.980587	 0.00000201
2	 0.40	 0.925102	 -0.359864	 0.925097	 0.00000446
3	 0.60	 0.838436	 -0.502025	 0.838429	 0.00000705
4	 0.80	 0.726310	 -0.614021	 0.726301	 0.00000949
5	 1.00	 0.594978	 -0.693883	 0.594966	 0.00001150
6	 1.20	 0.450946	 -0.741020	 0.450934	 0.00001287
7	 1.40	 0.300711	 -0.756142	 0.300698	 0.00001345
8	 1.60	 0.150505	 -0.741131	 0.150492	 0.00001312
9	 1.80	 0.006080	 -0.698880	 0.006068	 0.00001186
10	 2.00	 -0.127475	 -0.633100	 -0.127484	 0.00000969
11	 2.20	 -0.245878	 -0.548122	 -0.245884	 0.00000672
12	 2.40	 -0.345757	 -0.448676	 -0.345760	 0.00000308
13	 2.60	 -0.424711	 -0.339686	 -0.424710	 0.00000104
14	 2.80	 -0.481323	 -0.226060	 -0.481318	 0.00000543
15	 3.00	 -0.515142	 -0.112509	 -0.515132	 0.00000986
16	 3.20	 -0.526624	 -0.003377	 -0.526610	 0.00001409
17	 3.40	 -0.517047	 0.097494	 -0.517029	 0.00001790
18	 3.60	 -0.488396	 0.186875	 -0.488375	 0.00002110
19	 3.80	 -0.443236	 0.262225	 -0.443212	 0.00002350
20	 4.00	 -0.384566	 0.321735	 -0.384541	 0.00002499
21	 4.20	 -0.315673	 0.364343	 -0.315647	 0.00002548
22	 4.40	 -0.239982	 0.389717	 -0.239957	 0.00002493
23	 4.60	 -0.160915	 0.398208	 -0.160892	 0.00002336
24	 4.80	 -0.081762	 0.390790	 -0.081741	 0.00002085
25	 5.00	 -0.005562	 0.368970	 -0.005544	 0.00001749

