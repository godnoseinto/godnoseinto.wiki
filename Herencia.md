<p>La herencia es un mecanismo que permite aun objecto (hijos) heredar propiedades y comportamientos de otro objecto (padre), de esta manera se extiende la funcionalidad del otro objecto, veamoslo con un ejemplo por ejemplo tenemos

```Java
 public class Persona{
   private String nombre;
   private String primerApellido;
   private String segundoApellido;
   

   public String nombreCompleto(){
     StringBuffer sb = new StringBuffer(this.nombre)
        .append(" ")
        .append(this.primerApellido);
     if(this.segundoApellido != null
              && this.segundoApellido.equals("")){
       sb.append(" ").append(this.segundoApellido);
     }
     return sb.toString();
   }

```

<p>Aqui tenemos un objecto llamado Persona el cual vamos a heredar sus atributos y metodos hacia otros objectos en este ejemplo a los siguientes:</p>

```Java
  public class Medico extends Persona{
     private String especialidad;
      
  }
```

```Java
  public class Deportista extends Persona{
   private Integer participacionEventos;

  }
```

<p> Aqui vemos dos objetos Medico y Deportista, al menos representando un atributo que los diferencia pero se tiene en cuenta que estos heredan los atributos y metodos del objeto Persona</p>