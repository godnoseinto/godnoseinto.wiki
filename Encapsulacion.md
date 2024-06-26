<p>La encapsulacion es un mecanismo de proteccion o aislamiento de los atributos y metodos de un objeto, haciendo que no puedan ser modificados si no se tiene el medio necesario para acceder a ellos, previniendo efectos secundarios e interacciones que pueden comprometer a nuestro objecto</p>
<h2>Niveles de encapsulamiento</h2>
<ul>
 <li>Nivel cerrado: los atributos y metodos del objeto solo pueden ser accesdidos dentro del mismo.</li>
 <li>Nivel protegido: los atributos y metodos del objeto solo es accesible desde el propio objecto y sus objectos herederos.</li>
 <li>Nivel abierto: los atributos y metodos del objeto puede ser accedido desde cualquier otro objecto que lo utilice.</li>
</ul>
<h2>Modificadores de acceso</h2>
<ul>
 <li>Para el nivel cerrado suele usarse el modificador llamado <b>private</b></li>
 <li>Para el nivel protegido suele usarse el modificador llamado <b>protected</b></li>
 <li>Y para el nivel abierto suele usarse el modificador llamado <b>public</b></li>
</ul>
<p> Siguiendo los anteriores conceptos, para la definicion de los atributos de un objeto siempre se recmienda que estos utilicen el nivel cerrado declarandolos como por ejemplo en java:</p>

```Java
  private String marca;
  private String modelo;
  private String pais
```

<p>Y estos atributos deben ser manipulados por los metodos <b>get</b> y <b>set</b> de cada uno de los atributos o su equivalente en el lenguaje de programacion utilizado, quedando estos metodos como:</p>

```Java
  
  public String getMarca(){
   return marca;
  }
  
  public void setMarca(String marca){
   this.marca = marca;
  }

  public String getModelo(){
   return modelo;
  }
  
  public void setModelo(String modelo){
   this.modelo = modelo;
  }

  public String getPais(){
   return pais;
  }
  
  public void setPais(String pais){
   this.pais = pais;
  }

```
