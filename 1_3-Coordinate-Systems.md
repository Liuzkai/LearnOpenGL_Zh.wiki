# In Reder Loop

<pre>
//------------------------------Coordinate Systems---------------------------------
// 1. Model Matrix (事实上就是一个变换矩阵，用于移动旋转缩放等)  From Local Space To World Space
glm::mat4 model;
model = glm::rotate(model, glm::radians(-55.0f), glm::vec3(1.0f, 0.0f, 0.0f));
// 2. View Matrix (以相反于摄像机移动的方向移动整个场景)         From World Space To Camera(Eye) Space
glm::mat4 view;
view = glm::translate(view, glm::vec3(0.0f, 0.0f, -3.0f));
// 3. Projection Matrix (Orthographic vs Perspective)            From Camera(Eye) Space To Clip Space
glm::mat4 projection;
//persp:
projection = glm::perspective(glm::radians(45.0f), (float)screenWidth / screenHeight, 0.1f, 100.f);
//ortho:
projection = glm::ortho(-1.0f, 1.0f, -1.0f, 1.0f, -100.1f, 100.0f);

OurShader.use();
unsigned int modelLoc = glGetUniformLocation(OurShader.ID, "model");
glUniformMatrix4fv(modelLoc, 1, GL_FALSE, glm::value_ptr(model));
unsigned int viewLoc = glGetUniformLocation(OurShader.ID, "view");
glUniformMatrix4fv(viewLoc, 1, GL_FALSE, glm::value_ptr(view));
unsigned int projectLoc = glGetUniformLocation(OurShader.ID, "projection");
glUniformMatrix4fv(projectLoc, 1, GL_FALSE, glm::value_ptr(projection));
//---------------------------Coordinate Systems End-------------------------------
</pre>

# In Vertex Shader 

<pre>
#version 330 core
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec3 aColor;
layout (location = 2) in vec2 aCoords;

out vec3 ourColor;
out vec2 ourCoords;
//uniform float offset;

uniform mat4 model;
uniform mat4 view;
uniform mat4 projection;

void main()
{
    // Local Space --> World Space --> Camera Space --> Clip Space
    // 获得裁剪坐标后，OpenGl会自动进行 透视除法 和 裁剪
    gl_Position = projection * view * model * vec4(aPos ,  1.0);
    ourColor = aColor;
    ourCoords =vec2(aCoords.x,aCoords.y);
}
</pre>

# 法线的位移

法线在移动时，所使用的矩阵是：模型矩阵左上角的逆矩阵的转置矩阵(不等比缩放时必用)

注意 inverse 逆矩阵计算 消耗很大 避免在Shader中使用

<pre>
NormalWS = mat3(transpose(inverse(model))) * aNormal;
</pre>