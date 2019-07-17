# Create Shader Process

1. Create Vertex Shader

<pre>
myVs= glCreateShader(Gl_VERTEX_SHADER);  
glShaderSource(myVs, 1, &vShaderCode, NULL);  
glCompileShader(myVs);
//check
glGetShaderiv(myVs, GL_COMPILE_STATUS,&success);
if(!success)
{
    glGetShaderInfoLog(myVs, 1024, NULL, infoLog);
    return infoLog;
}
</pre>

2. Create Fragment Shader

<pre>
myFs= glCreateShader(GL_FRAGMENT_SHADER);  
glShaderSource(myFs, 1, &fShaderCode, NULL);  
glCompileShader(myFs);
//check
glGetShaderiv(myFs, GL_COMPILE_STATUS,&success);
if(!success)
{
    glGetShaderInfoLog(myFs, 1024, NULL, infoLog);
    return infoLog;
}
</pre>

3. Create Program

<pre>
myPrg = glCreateProgram();  
</pre>

4. Link Program
<pre>
glAttachShader(myPrg, myVs);
glAttachShader(myPrg, myFs);
glLinkProgram(myPrg);
glGetProgramiv(myPrg, GL_LINK_STATUS, &success);
if(success)
{
    glGetProgramiv(myPrg, 1024, NULL, infoLog);
    return infoLog;
}
</pre>

5. Delete Shaders

<pre>
glDeleteShader(myVs);
glDeleteShader(myFs);
</pre>