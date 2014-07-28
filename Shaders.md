piccolo elenco degli shaders:

#####grsD
Questo shader è il più semplice: una sola texture *(diffuse)* e basta.

```shader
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