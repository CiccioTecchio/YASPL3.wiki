This is an example of YASPL script
```c
head

int i=0;
double pi =0;
string error = "Inserisci un numero positivo";

def glSeries(in int maxIter,inout double pi){

double i;
int s = 1;
for(i:1:(maxIter*2)+1:2){
pi = pi + (s * (4/i));
s = -s;
}
}

start
"inserisci un numero di iterazioni > di 0\n"->;
i<-;
while(i<=0)do{
i<-;
error->;
}
glSeries(i, pi);
"Pi approssimato a ", i," iterazione vale, ",pi,"\n"->;
```

This is the C code generated from YASPL script
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <math.h>

typedef int bool;
#define false 0
#define true 1
#define PB(b)(b?"true":"false")
typedef char *string;
int i = 0;
double pi = 0;
string error = "Inserisci un numero positivo";

void
glSeries (int maxIter, double *pi)
{
  double i;
  int s = 1;
  for (i = 1; i < maxIter * 2 + 1; i = i + 2)
    {
      *pi = *pi + s * 4 / i;
      s = -s;
    }
}


int
main (void)
{
  error = malloc (256 * sizeof (char));
  strcpy (error, "Inserisci un numero positivo");
  printf ("%s", "inserisci un numero di iterazioni > di 0\n");
  scanf ("%d", &i);
  while (i <= 0)
    {
      scanf ("%d", &i);
      printf ("%s", error);
    }
  glSeries (i, &(pi));
  printf ("%s%d%s%lf%s", "Pi approssimato a ", i, " iterazione vale, ", pi,
	  "\n");
  free (error);
  return 0;
}

```