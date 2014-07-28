piccolo elenco degli shaders:

####Premessa
Ogni materiale ha la possibilità di modificare alcuni valori di default:
```
    diffuse 1 1 1 1
    specular 0 0 0 0 1
    ambient 1 1 1
    emissive 0 0 0

    scene_blend default
    depth_write default
    depth_check default
    alpha_rejection default
    transparent_sorting default
    polygon_mode default
```
> ####Descrizione valori:
> 
> [ambient](http://www.ogre3d.org/docs/manual/manual_16.html#ambient)
> 
> [diffuse](http://www.ogre3d.org/docs/manual/manual_16.html#diffuse)
> 
> [specular](http://www.ogre3d.org/docs/manual/manual_16.html#specular)
> 
> [emissive](http://www.ogre3d.org/docs/manual/manual_16.html#emissive)

> [scene_blend](http://www.ogre3d.org/docs/manual/manual_16.html#scene_005fblend)
> 
> [depth_write](http://www.ogre3d.org/docs/manual/manual_16.html#depth_005fwrite)
> 
> [depth_check](http://www.ogre3d.org/docs/manual/manual_16.html#depth_005fcheck)
> 
> [alpha_rejection](http://www.ogre3d.org/docs/manual/manual_16.html#alpha_005frejection)
> 
> [transparent_sorting](http://www.ogre3d.org/docs/manual/manual_16.html#transparent_005fsorting)
> 
> [polygon_mode](http://www.ogre3d.org/docs/manual/manual_16.html#polygon_005fmode)

#####grsD
Questo shader è il più semplice: una sola texture *(diffuse)* e basta.

esempio:
```
material roada63
{
	parent grsD
    diffuseMap textures/road_tarmac002.dds
}
```

#####grsDN
Shader con Diffuse e Normal.

#####grsDS
Shader con Diffuse e Spec.

#####grsDNS
Shader classico con Diffuse, Normal e Spec.