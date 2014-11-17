piccolo elenco degli shaders:

### Premesse

Sono supportati al massimo 6 canali UVmap.

Per "colorare" le texture di base con il Vertex Paint occorre utilizzare una mappa "Composite" con il layer di base della texture e un layer aggiuntivo con una mappa "Vertex Color" applicata.
La mappa "Composite" deve contenere nel nome il suffisso "mul" o "add" (Esempio: "asfalto_mul" o semplicemente "mul").
- "mul" per moltiplicare la mappa di vertex paint su quella sottostante
- "add" per aggiungere la mappa di vertex paint su quella sottostante 


Ogni materiale ha la possibilità di modificare alcune proprietà di default, ereditati dalle proprietà standard di Ogre:
 
* [ambient](http://www.ogre3d.org/docs/manual/manual_16.html#ambient) 1 1 1
* [diffuse](http://www.ogre3d.org/docs/manual/manual_16.html#diffuse) 1 1 1 1
* [specular](http://www.ogre3d.org/docs/manual/manual_16.html#specular) 0 0 0 0 1
* [emissive](http://www.ogre3d.org/docs/manual/manual_16.html#emissive) 0 0 0 
* [scene_blend](http://www.ogre3d.org/docs/manual/manual_16.html#scene_005fblend) default
* [depth_write](http://www.ogre3d.org/docs/manual/manual_16.html#depth_005fwrite) default
* [depth_check](http://www.ogre3d.org/docs/manual/manual_16.html#depth_005fcheck) default
* [alpha_rejection](http://www.ogre3d.org/docs/manual/manual_16.html#alpha_005frejection) default
* [transparent_sorting](http://www.ogre3d.org/docs/manual/manual_16.html#transparent_005fsorting) default
* [polygon_mode](http://www.ogre3d.org/docs/manual/manual_16.html#polygon_005fmode) default

***

### Tabella riassuntiva degli shaders
°     |Nome         |:+1:|D                 |N                 |S                 | UV               |V Mix             |V P               |
------|-------------|----|------------------|------------------|------------------|------------------|------------------|------------------|  
**1** |grsD         |:+1:|:white_check_mark:|                  |                  |                  |                  |                  |
**2** |grsD_VM      |:+1:|:white_check_mark:|                  |                  |                  |:white_check_mark:|                  |
**3** |grsD_VP      |:+1:|:white_check_mark:|                  |                  |                  |                  |:white_check_mark:|
**4** |grsD_UV_VM   |:+1:|:white_check_mark:|                  |                  |:white_check_mark:|:white_check_mark:|                  |
**5** |grsDN        |:+1:|:white_check_mark:|:white_check_mark:|                  |                  |                  |                  |
**6** |grsDN_VM     |:+1:|:white_check_mark:|:white_check_mark:|                  |                  |:white_check_mark:|                  |
**7** |grsDN_VP     |:+1:|:white_check_mark:|:white_check_mark:|                  |                  |                  |:white_check_mark:|
**8** |grsDN_UV     |:+1:|:white_check_mark:|:white_check_mark:|                  |:white_check_mark:|                  |                  |
**9** |grsDN_UV_VM  |:+1:|:white_check_mark:|:white_check_mark:|                  |:white_check_mark:|:white_check_mark:|                  |
**10**|grsDN_UV_VP  |:+1:|:white_check_mark:|:white_check_mark:|                  |:white_check_mark:|                  |:white_check_mark:|
**11**|grsDS        |:+1:|:white_check_mark:|                  |:white_check_mark:|                  |                  |                  |
**12**|grsDS_VM     |:+1:|:white_check_mark:|                  |:white_check_mark:|                  |:white_check_mark:|                  |
**13**|grsDS_VP     |:+1:|:white_check_mark:|                  |:white_check_mark:|                  |                  |:white_check_mark:|
**14**|grsDS_UV     |:+1:|:white_check_mark:|                  |:white_check_mark:|:white_check_mark:|                  |                  |
**15**|grsDS_UV_VM  |:+1:|:white_check_mark:|                  |:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |
**16**|grsDS_UV_VP  |:+1:|:white_check_mark:|                  |:white_check_mark:|:white_check_mark:|                  |:white_check_mark:|
**17**|grsDNS       |:+1:|:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |                  |                  |
**18**|grsDNS_VM    |:+1:|:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |:white_check_mark:|                  |
**19**|grsDNS_VP    |:+1:|:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |                  |:white_check_mark:|
**20**|grsDNS_UV    |:+1:|:white_check_mark:|:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |                  |
**21**|grsDNS_UV_VM |:+1:|:white_check_mark:|:white_check_mark:|:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |
**22**|grsDNS_UV_VP |:+1:|:white_check_mark:|:white_check_mark:|:white_check_mark:|:white_check_mark:|                  |:white_check_mark:|


Negli esempi utilizzo queste textures qui:
> grazie a http://awesometextures.blogspot.it/


|Texture diffuse `wood_D`                             |Texture normal `wood_N`                            |
|:---------------------------------------------------:|:-------------------------------------------------:|
|[![Diffuse texture](img/wood_D.jpg)](img/wood_D.png) |[![Normal texture](img/wood_N.jpg)](img/wood_N.png)|
|Texture specular `wood_S`                            |                                                   |
|[![Specular texture](img/wood_S.jpg)](img/wood_S.png)|                                                   |
##[[grsD]]

##[[grsDN]]


##[[grsDS]]

***
##grsDNS
Shader classico con Diffuse, Normal e Spec.

Questo è il più completo, con le 3 textures.
```ini
material roadaDiffuseNormalSpec
{
    parent grsDNS
    specular 1 1 1 1 128
    diffuseMap textures/road_tarmac002.dds
    normalMap textures/black_line_1_bump.dds
    specMap textures/spec_1.png
}
```
:warning: Anche qui, come per il DS bisogna valorizzare lo specular, altrimenti non si vede la riflessione.