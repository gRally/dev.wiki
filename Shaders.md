piccolo elenco degli shaders:

####Premessa
Ogni materiale ha la possibilità di modificare alcuni valori di default:
```
    diffuse 1 1 1 1
    specular 0 0 0 0 1
    [ambient](http://www.ogre3d.org/docs/manual/manual_16.html#ambient) 1 1 1
    emissive 0 0 0

    scene_blend default
    depth_write default
    depth_check default
    alpha_rejection default
    transparent_sorting default
    polygon_mode default
```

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