# 冯氏光照模型(Phong Lighting Model)

**冯氏光照模型(Phong Lighting Model)**：一个通过计算环境光，漫反射，和镜面光分量的值来估计真实光照的模型。


   


    //-----------Phong Light Mode--------

    // * ambient
    float ambientStrength = 0.3;
    vec3 ambient = lightColor * ambientStrength;

    // diffuse -----> Normal & LightDir
    vec3 Normal = normalize(NormalWS);
    vec3 LightVector = normalize(lightPos - PosWS);
    float diff = max(dot(Normal,LightVector),0.0);
    vec3 diffuse = diff * lightColor;

    // specular ------> viewDir & reflect
    float specularStrength = 0.5;
    vec3 cameraDir = normalize(cameraPos - PosWS);
    vec3 reflectDir = reflect(-LightVector, Normal);
    float spec = pow(max(dot(cameraDir,reflectDir),0.0),32);
    vec3 specular = specularStrength * spec * lightColor;


    // result
    vec3 result = (ambient + diffuse + specular) * objectColor;

    FragColor = vec4(result,1.0);




# 关键点：
* **ambient** ：灯光的分量控制，均匀分布全部物体
* **diffuse** ：灯光方向与法线方向的角度决定。背向灯光的物体不会被照亮
* **specular** : 反射光线与视角的角度决定。镜面反射