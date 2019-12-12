# Ordenamiento de listas
## Burbuja 
Es el algoritmo más sencillo probablemente. Ideal para empezar. Consiste en ciclar repetidamente a través de la lista, comparando elementos adyacentes de dos en dos. Si un elemento es mayor que el que está en la siguiente posición se intercambian. Es un algoritmo estable. El inconveniente es que es muy lento.
### Ejm: 
  
    publicstatic int[] OrdenarBurbuja(int[] n){
        int temp;
        int t = n.length;
        for (int i = 1; i < t; i++) {
            for (int k = t- 1; k >= i; k--) {
                if(n[k] < n[k-1]){
                    temp = n[k];
                    n[k] = n[k-1];
                    n[k-1]=  temp;
                }//fin if
            }// fin 2 for
        }//fin 1 for
        return n;
    }//fin

## Inserción 
Es una manera muy natural de ordenar para un ser humano, y puede usarse fácilmente para ordenar un mazo de cartas numeradas en forma arbitraria.

La idea de este algoritmo de ordenación consiste en ir insertando un elemento de la lista ó un arreglo en la parte ordenada de la misma, asumiendo que el primer elemento es la parte ordenada, el algoritmo ira comparando un elemento de la parte desordenada de la lista con los elementos de la parte ordenada, insertando el elemento en la posición correcta dentro de la parte ordenada, y así sucesivamente hasta obtener la lista ordenada.
### Ejm:
    
    Proceso OrdenamientoInsercion
       public class Insercion {
           public static void main(String[] args){
           int A[]={5, 2, 4, 6, 1, 3};
           mostrarArreglo(A);
           ordenar(A);
           mostrarArreglo(A);
       }
       public static void OrdenamientoInsercion (int a[])
          int clave, i, N=a.leght;
          for (int j=1; j<N; j++){
              clave= a[j];
              i=j-1;
              while (i>-1 && a[i]>clave){
                  a[i+1] = a[i];
                  i=i-1
              }
              a[i+1]=clave; 
           }
        }
       public static void MostrarArreglo (int a[]){
           for (int i=1; i<=a.leght; i++){
               System.out.print(a[i-1]+" ");
           }
           System.out.print("/n ");

       }
}

## Selección
Al igual que el algoritmo de inserción es muy trivial, puesto que recorre el vector o la lista, buscando el elemento mas pequeño y colocandolo en la posición 0 del vector, y así sucesivamente n-1 veces, tanto de grande como sea el vector.
### Ejm:
    static void seleccion_lims(int T[], int inicial, int final)
    {
      int i, j, indice_menor;
      int menor, aux;
      for (i = inicial; i < final - 1; i++) {
        indice_menor = i;
        menor = T[i];
        for (j = i; j < final; j++)
          if (T[j] < menor) {
    indice_menor = j;
       menor = T[j];
          }
        aux = T[i];
        T[i] = T[indice_menor];
        T[indice_menor] = aux;
      }
    } 
