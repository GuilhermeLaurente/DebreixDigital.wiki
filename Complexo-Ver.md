```
PImage ver1, ver2;
int giro2, mouse2, mou2;
ComplexoVer ver;
```
```
  ver1 = loadImage("complexo_ver.png");
  ver2 = loadImage("complexo_ver2.png");
```
```
    ver = new ComplexoVer();
    ver.complexo();
```
```
class ComplexoVer 
{
  void complexo()
  {
    [...]
  }
}
```
```
    background(255);
```
```
    raio1 = int(map(encoder1, 0, height, 0, 50));
    raio2 = int(map(encoder2, 0, height, 0, 50));
```
```
    pushMatrix();
    translate(width/2, height/2);
    rotate(radians(giro*raio1));
    image(ver1, 0, 0);
    popMatrix();
```
```
    pushMatrix();
    translate(width/2, height/2);
    rotate(radians(giro*raio2));
    image(ver2, 0, 0);
    popMatrix();
```
```
    giro = giro+1;
```