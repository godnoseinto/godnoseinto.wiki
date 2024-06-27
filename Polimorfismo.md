<p>En terminos generales el polimorfismo es la capacidad de adoptar varias formas, llevandolo al ambito de la programacion es una forma de reutilizar el codigo. Existen distintos tipos de polimorfismo, a continuacion los describo: </p>
<ul>
<li><p>Polimorfismo de subtipos: este tipo de polimorfismo puede trabajarse de dos formas siendo la primera es el single dispatch es el cual decide cual de los metodos declarados se va a utilizar dada su definicion, por ejemplo tenemos:</p>

```Java
    x.getMetodoSingle();
```
<p>El compilador en tiempo de ejecucion dependiendo si hay mas de este metodo declarado, sabra cual es el que se debe utilizar dependiendo del tipo de dato utilizado para x.
El otro tipo utilizado comunmente en este tipo de polimorfismo es el multiple dispatch el cual tienen en cuenta la firma del metodo dado por el tipo de los argumentos de este, como por ejemplo tenemos:</p>

```Java

       public Integer suma(Integer a, Integer b){
        return a + b; 
      }

      public Integer suma(Integer a, Integer b, Integer c){
        return a + b + c;
      }

      public Integer suma(String a, Integer b){
         return Integer.parseInt(a) + b;
      }

```

<p> Dada la anterior definicion es el compilador el que decidira cual de esos metodos se utilizara basandose en cual es el metodo declarado dentro del codigo; digamos que se colocamos suma(5,8) en este caso el metodo que se estaria invoncando seria el primero.</p></li>
<li>Polimorfismo parametrico: se resume en la capacidad de generar codigo de manera general y abstracta, 
</ul>