```
PImage frente, texto, r1, r2, r3;
int giro, raio1, raio2, raio3;
RaloRato ralo;
```

```
  frente = loadImage("frente.png");
  texto = loadImage("texto.png");
  r1 = loadImage("r1.png");
  r2 = loadImage("r2.png");
  r3 = loadImage("r3.png");
```

```
class RaloRato
{
  void rato()
  {

   [..]

  }
}
```

```
ralo = new RaloRato();
ralo.rato();
```

```
background(255);
```

```
    raio1 = int(encoder1*0.3);
    raio2 = int(encoder2);
    if(raio1 > 10){
    raio3 = int(encoder2*0.3);
    }
```

```
    pushMatrix();
    translate(width/2, height/2);
    rotate(radians(giro*raio1));
    image(r1, 0, 0);
    popMatrix();
```

```

    pushMatrix();
    translate(width/2, height/2);
    rotate(radians(giro*raio2));
    image(r2, 0, 0);
    popMatrix();
```

```
    pushMatrix();
    translate(width/2, height/2);
    rotate(radians(giro*raio3));
    image(r3, 0, 0);
    popMatrix();
```

```
    pushMatrix();
    translate(width/2, height/2);
    image(frente, 0, 0);
    rotate(radians(-giro*raio1));
    image(texto, 0, 0);
    popMatrix();
```

```
    giro = giro+1;
```

Código completo:   
[ralo_rato.pde](https://github.com/GuilhermeLaurente/DebreixDigital/blob/master/ralo_rato.pde)