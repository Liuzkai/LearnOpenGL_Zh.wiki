# Setup Textures

1. Generate Texture

<pre>
    unsigned int texture[2];
    glGenTextures(2, texture);
</pre>

Bind for setting:

<pre>
    glBindTexture(GL_TEXTURE_2D, texture[0]);
</pre>

2. Warp and Filter

<pre>
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
</pre>

3. Read Texture Data and Generate Mipmap

<pre>
    int width, height, nrChannels;
    unsigned char* data = stbi_load("G:/GitHub/OpenGL/LearnOpenGL_Zh/LearnOpenGL/resource/container.jpg", &width, &height, &nrChannels, 0);
    if (data)
    {
        glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, width, height, 0, GL_RGB, GL_UNSIGNED_BYTE, data);
        glGenerateMipmap(GL_TEXTURE_2D);
    }
    else
    {
        std::cout << "Failed to load texture" << std::endl;
    }
    stbi_image_free(data);
</pre>

4. Set Texture to Sampler

<pre>
    //设置每个着色器采样器属于哪个纹理单元,这个只设置一次即可。
    OurShader.use();
    OurShader.setInt("texture0", 0);
    OurShader.setInt("texture1", 1);//可以直接输入数字
</pre>

5. Active Texture Unit

<pre>
    //《纹理单元》
    //一个纹理的位置值通常称为一个纹理单元，通过把纹理单元赋值给采样器，使用glActiveTexture激活纹理单元，传入我们需要使用的纹理单元。（每个纹理单元可采样一张图片）

    //绑定两个纹理到对应的纹理单元，然后定义哪个uniform采样器对应哪个纹理单元
    glActiveTexture(GL_TEXTURE0);//以通过GL_TEXTURE0 + 8的方式获得GL_TEXTURE8
    glBindTexture(GL_TEXTURE_2D, texture[0]);
    glActiveTexture(GL_TEXTURE0+1);
    glBindTexture(GL_TEXTURE_2D, texture[1]);
</pre>

