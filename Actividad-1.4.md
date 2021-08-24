Actividad 1.4 A01730700
Ejecutar el código de integral definida por método del trapecio (paralelizado) y defina el número de threads óptimo para su solución usando 1x108 puntos en el intervalo de [0,1] de la función 41+x2 . Realice una gráfica mostrando la forma en que cada uno de los threads solicitados atiende el llamado de servicio. Trabajo individual en formato de reporte. La entrega es en github (código + wiki)

Gracias a la gráfica logramos observar como llega un punto en que la cantidad de threads aunque los aumentes no reduce el tiempo en que se realiza la tarea, por lo que se pueden ahorrar recursos al mantenernos en ese umbral.
El código se encuentra como integral_thread.c
![](https://github.com/JuveMercado/Multiprocesadores/blob/main/threads%20vs%20tiempo.jpg)

Código 

#include<stdio.h>
#include<omp.h>
static long num_pasos = 100000000;
double paso;
//#define NUM_THREADS 1

void main()
{
    int NUM_THREADS, j;
    for(NUM_THREADS=1; NUM_THREADS<1000; NUM_THREADS++){

    int i, nthreads;
    double pi, sum[NUM_THREADS];
    paso = 1.0/num_pasos;
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();
    #pragma omp parallel
    {
        int i, id, nthrds; double x;
        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();
        if(id==0)
            nthreads=nthrds;
            for (i=id, sum[id]=0.0; i<num_pasos; i=i+nthrds)
            {
                x=(i+0.5)*paso;
                sum[id]+=4.0/(1.0+x*x);
            }
    }

    for (i=0,pi=0.0;i<nthreads;i++){
        pi+=sum[i]*paso;
    }
    const double endTime = omp_get_wtime();
    //printf("%d. pi = (%lf)\n", NUM_THREADS, pi);
    printf("%lf\n", (endTime - startTime));
    }
}
