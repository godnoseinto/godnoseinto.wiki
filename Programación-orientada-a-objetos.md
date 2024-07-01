<p>La programación orientada (POO) a objetos es un paradigma de programación que se basa en el uso de objetos para modelar conceptos y problemas del mundo real. En la POO, un objeto es una entidad que contiene datos y métodos que actúan sobre dichos datos. Una clase es un modelo o una plantilla que define las propiedades y comportamientos de un objeto.</p>
<h2>¿Objetos?</h2>
<p>En todo momento nos encontramos rodeados de objetos, tu taza de café, tu teléfono, tu bicicleta, etc. Estos objetos tienen características y comportamientos. Basado en lo anterior se modelan las entidades reales como "objetos", como por ejemplo esta definición de un coche:<p/>

```Java
public class Coche {
   private String marca;
   private String modelo;
   private String pais;

   public String describir(Coche coche){
     return "Este coche es de la marca"+this.marca+" y su modelo es" + this.modelo+" ensamblado en " + this.pais
   }
}
```
