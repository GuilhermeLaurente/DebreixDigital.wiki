```

```
```
  Poesia = loadImage("pp.png");
  pOesia = loadImage("oo.png");
  poEsia = loadImage("ee.png");
  poeSia = loadImage("ss.png");
  poesIa = loadImage("ii.png");
  poesiA = loadImage("aa.png");
  POESIA = loadImage("pingo.png");
  cardeal = loadImage("poesia_cardeal_cardeal.png");
```
```
PImage Poesia, pOesia, poEsia, poeSia, poesIa, poesiA, POESIA,cardeal; 

int p, o, e, s, i, a;
int mov;

boolean pp = false;
boolean oo = false;
boolean ee = false;
boolean ss = false;
boolean ii = false;
boolean aa = false;

PoesiaCardeal poesiacardeal;
```

```
class PoesiaCardeal
{
  void poesia_cardeal()
  {
    [...]
  }
}
```

```
poesiacardeal = new PoesiaCardeal();
poesiacardeal.poesia_cardeal();
```
```
translate(displayWidth/2, displayHeight/2);
image(cardeal,0,0);
rotate(radians(encoder2));
mov = int( encoder1 * 10);
image(POESIA, 0, 0);
```
```
  if (mov <=640) {
    image(Poesia, 0, -640+mov);
  } else {
    image(Poesia, 0, 0);
  }
```
```
  if (mov <= 430) {
    image(pOesia, -mov+430, (mov)+(mov*0.5)-645);
  } else {
    image(pOesia, 0, 0);
  }
```
```
  if (mov <= 870) {
    image(poEsia, -mov+870, (mov)-((mov*0.5))-435);
  } else {
    image(poEsia, 0, 0);
  }
```
```
  if (mov <= 880) {
    image(poeSia, (((-mov))+880), 0);
  } else {
    image(poeSia, 0, 0);
  }
```
```
  if (mov <= 730) {
    image(poesIa, -mov+730, (-mov)+(mov*0.5)+365);
  } else {
    image(poesIa, 0, 0);
  }
```
```
  if (mov <= 410) {
    image(poesiA, -mov+410, (-mov)-(mov*0.5)+615);
  } else {
    image(poesiA, 0, 0);
  }
```