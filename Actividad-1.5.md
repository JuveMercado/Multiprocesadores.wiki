Este es el espacio de la actividad 1.5 de la materia de multiprocesadores
Desarrollar el código de paralelización para resolver de forma numérica ∫21dxx considerando 1×108 puntos en el intervalo de integración. Mostrar sus resultados en Github, junto con el número óptimo de threats para este ejercicio

![Threads vs tiempo](https://github.com/JuveMercado/Multiprocesadores/blob/main/Actividad%201_5/threads%20vs%20tiempo%20act1_5.jpg)

Gracias a la gráfica pudimos concluir que el uso más óptimo de threads sería de 35, ya que después de eso no encontramos alguna mejoría en cuanto al tiempo en que se ejecuta la tarea.

...
#include <stdio.h>

#include <omp.h>

static long num_paso = 10000000; 
double paso;
#define NUM_THREADS 40

void main(int argc, char const *argv[])
{
	int i, nthrads; double pi, sum[NUM_THREADS];
	paso = 1.0/num_paso; 
	omp_set_num_threads(NUM_THREADS);
	const double start = omp_get_wtime();
	#pragma omp parallel
	{
		int i, id, nthrds; 
		double x;
		id = omp_get_thread_num(); 
		nthrds = omp_get_num_threads();
		if (id == 0)
		{
			nthrads = nthrds;
		}
		for (i = id, sum[id] = 0.0; i < num_paso;i=i+nthrds)
		{
			x = (i+0.5)*paso+1;
			sum[id]+=(1/x);
		}
	}
	for (i=0,pi=0.0;i<nthrads;i++) {
		pi+=sum[i]*paso;
	}
	const double end = omp_get_wtime();
	//printf("Area %lf\n", pi);
	printf("%lf\n", (end - start));
}
...