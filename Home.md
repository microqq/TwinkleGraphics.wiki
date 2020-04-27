
- [**Twinkle Graphics**](#Twinkle-Graphics)
  - [1. **Twinkle Shading**](#1-Twinkle-Shading)
    - [1.1 **第一个三角形**](#11-第一个三角形)
    - [参考文档](#参考文档)
    - [1.2 **基本几何体**](#12-基本几何体)
      - [1.2.1 **基于球坐标系生成球体**（https://zh.wikipedia.org/wiki/%E7%90%83%E5%BA%A7%E6%A8%99%E7%B3%BB）](#121-基于球坐标系生成球体httpszhwikipediaorgwikiE79083E5BAA7E6A899E7B3BB)
      - [1.2.2 **立方体均匀细分生成球体**](#122-立方体均匀细分生成球体)
      - [1.2.3 **基于 Icosahedron 生成球体**](#123-基于-Icosahedron-生成球体)
      - [1.2.4 **矩形、立方体**](#124-矩形立方体)
      - [1.2.5 **直线渲染**](#125-直线渲染)
      - [1.2.6 **贝塞尔曲线、B 样条曲线？**](#126-贝塞尔曲线B-样条曲线)
      - [1.2.7 **无限平面**](#127-无限平面)
      - [1.2.8 **曲面？**](#128-曲面)
      - [1.2.9 **发丝？**](#129-发丝)
    - [参考文档](#参考文档-1)
    - [1.3 **纹理**](#13-纹理)
      - [1.3.1 **一维纹理**](#131-一维纹理)
      - [1.3.2 **二维纹理**](#132-二维纹理)
      - [1.3.3 **三维纹理**](#133-三维纹理)
      - [1.3.4 **立方体纹理**](#134-立方体纹理)
      - [1.3.5 **程序纹理生成**](#135-程序纹理生成)
      - [1.3.6 **纹理空间**](#136-纹理空间)
      - [1.3.7 **生成法线贴图**](#137-生成法线贴图)
    - [1.4 **抗锯齿**](#14-抗锯齿)
      - [1.4.1 **硬件抗锯齿**](#141-硬件抗锯齿)
      - [1.4.2 **软件抗锯齿**（全屏或局部）](#142-软件抗锯齿全屏或局部)
    - [1.5 **实时透明渲染**（可参考：https://zhuanlan.zhihu.com/p/49164063 及引文）](#15-实时透明渲染可参考httpszhuanlanzhihucomp49164063-及引文)
      - [1.5.1 **Alpha Blend**](#151-Alpha-Blend)
      - [1.5.2 **OIT**](#152-OIT)
    - [1.6 **光照和阴影**](#16-光照和阴影)
      - [1.6.1 **Ambient**](#161-Ambient)
      - [1.6.2 **Lambert**](#162-Lambert)
      - [1.6.3 **Blinn-Phong**](#163-Blinn-Phong)
      - [1.6.4 **Shadow Volume**](#164-Shadow-Volume)
      - [1.6.5 **Classic Shadow Mapping**](#165-Classic-Shadow-Mapping)
      - [1.6.6 **LLSM**](#166-LLSM)
      - [1.6.7 **CSM**](#167-CSM)
      - [1.6.8 **TSM**](#168-TSM)
    - [1.7 **延迟渲染**](#17-延迟渲染)
    - [1.8 **环境遮挡**（AO）](#18-环境遮挡AO)
      - [1.8.1 **SSAO**](#181-SSAO)
      - [1.8.2 **HBAO**](#182-HBAO)
      - [1.8.3 **HDAO**](#183-HDAO)
    - [1.9 **PBR**](#19-PBR)
      - [1.9.1 **BRDF**](#191-BRDF)
      - [1.9.2 **BSDF**](#192-BSDF)
      - [1.9.3 **次表面散射**（SSS）](#193-次表面散射SSS)
    - [1.10 **Image Based Effect**](#110-Image-Based-Effect)
    - [1.11 **体素渲染**](#111-体素渲染)
    - [1.12 **全局光照**](#112-全局光照)
    - [1.13 **三维重建**](#113-三维重建)
    - [1.14 **风格化渲染**](#114-风格化渲染)
  - [2. **Twinkle RayTracing**](#2-Twinkle-RayTracing)
  - [3. **编译、链接**](#3-编译链接)

# **Twinkle Graphics**
Twinkle Graphics 的目的是将学习中的计算机图形学知识做一个系统性的总结，本文表述不正确的欢迎指正，本文每一章会详列所有参考文档，若引述不当，也请指正！
  
好的，开始了！

## 1. **Twinkle Shading**
Twinkle Shading 的内容基于 OpenGL 开发（或许后续还会考虑 OpenGL ES、Vulkan），下面是部分章节目录。
### 1.1 **第一个三角形**

* 搭建环境

本章介绍搭建 OpenGL 开发的基础环境，渲染第一个三角形。本文使用 GLFW[[2]][refid_1_1_2] 来创建显示窗口和渲染上下文（Render Context），Windows 平台可以直接下载 64 位或者 32 位二进制文件，如下图：

<div align=center>
<img src="https://raw.githubusercontent.com/wiki/microqq/TwinkleGraphics/images/image1_1_1.png" width=400 />
<!-- ![这里写图片描述](https://raw.githubusercontent.com/wiki/microqq/TwinkleGraphics/images/image1_1_1.png) -->
<p align="center">图 1.1.1 (截自 GLFW 官网)</p>
</div>

Linux 平台需要编译 GLFW 源代码，编译过程可参考[[3]][refid_1_1_3]。

OpenGL 本身一个图形标准规范，不同的厂商针对不同的显卡会有不同的实现，因此我们还需要一个跨平台的 C++ 扩展加载库 GLEW[[4]][refid_1_1_4]，它可以快速有效的确定目标平台 OpenGL 扩展。 同样，与使用 GLFW 类似，Windows 平台可以下载 64 或 32 位二进制安装文件，Linux 平台需自行编译。

数学库使用 GLM[[5]][refid_1_1_5]。

GUI 方面则使用 Dear ImGui(ImGui-glfw)[[6]][refid_1_1_6]，拷贝相应文件放在 ThirdParty 目录下：
<div align=center>
<img src="images/image1_1_2.png" width=200 />
<!-- ![这里写图片描述](https://raw.githubusercontent.com/wiki/microqq/TwinkleGraphics/images/image1_1_1.png) -->
<p align="center">图 1.1.2 </p>
</div>

编写 CMakeLists：
```CMake
set(CMAKE_INCLUDE_CURRENT_DIR ON)

set(IMGUI_SRCs 
    ${CMAKE_CURRENT_LIST_DIR}/imgui.cpp
    ${CMAKE_CURRENT_LIST_DIR}/imgui_impl_opengl3.cpp
    ${CMAKE_CURRENT_LIST_DIR}/imgui_impl_glfw.cpp
    ${CMAKE_CURRENT_LIST_DIR}/imgui_draw.cpp
    ${CMAKE_CURRENT_LIST_DIR}/imgui_widgets.cpp
    ${CMAKE_CURRENT_LIST_DIR}/imgui_demo.cpp
)

add_library(imgui SHARED
    ${IMGUI_SRCs}
)
target_include_directories(imgui PUBLIC 
    ${CMAKE_CURRENT_LIST_DIR}
)
target_compile_definitions(imgui PUBLIC IMGUI_IMPL_OPENGL_LOADER_GLEW=1)

if(${CMAKE_SYSTEM_NAME} STREQUAL "Windows")
    target_link_libraries(imgui OpenGL32.lib)
    target_link_libraries(imgui ${GLEWLIBDIR}/glew32.lib)
    target_link_libraries(imgui ${GLFWLIBDIR}/libglfw3dll.a)
endif()
``` 

* 第一个三角形

<div align=center>
<img src="images/image1_1_3.png" width=200 />
<!-- ![这里写图片描述](https://raw.githubusercontent.com/wiki/microqq/TwinkleGraphics/images/image1_1_1.png) -->
<p align="center">图 1.1.3 </p>
</div>

TwinkleShading 参考 Ogre 的插件模式编写，将每一章主题编写成一个插件，例如本章 "FirstTriangle" 就是一个独立的插件,twFirstTrianglePlugin.cpp 文件中定义插件加载和卸载方法：
```C++
namespace TwinkleGraphics
{
    static FirstTriangle* plugin = nullptr;
    extern "C" __TWExport Plugin* InstallPlugin(PluginManager*);
    extern "C" __TWExport void UnInstallPlugin(PluginManager*);

    extern "C" __TWExport Plugin *InstallPlugin(PluginManager *pluginMgr)
    {
        std::string name = "1.FirstTriangle";
        plugin = new FirstTriangle(name);

        pluginMgr->InstallPlugin(plugin);

        return plugin;
    }

    extern "C" __TWExport void UnInstallPlugin(PluginManager *pluginMgr)
    {
        pluginMgr->UnInstallPlugin(plugin);
        SAFE_DEL(plugin);
    }
} // namespace TwinkleGraphics
```



twFirstTriangle.h 文件中定义了插件：
```C++
class FirstTriangle : public GLPlugin
{
public:
    FirstTriangle(std::string& name);
    ~FirstTriangle();

    virtual void Install() override;
    virtual void UnInstall() override;

private:
    TriangleView* _view;
};
```

从上面代码中可以看到其中声明了一个对象指针:
```C++
TriangleView* _view;
```
“第一个三角形”渲染相关代码都编写在类 TriangleView 中，Initialize 方法定义如下：
```C++
void TriangleView::Initialize()
{
    //create triangle vertices & elements(indices)
    float32 vertices[3][3] = {
        {-1.0f, -1.0f, 0.0f},
        {1.0f, -1.0f, 0.0f},
        {0.0f, 1.0f, 0.0f}
    };
    uint32 elements[3] = {
        0, 1, 2
    };

    //create vertex buffer object
    _vbos = new uint32[1];
    glGenBuffers(1, _vbos);
    _ebos = new uint32[1];
    glGenBuffers(1, _ebos);

    //bind element array buffer, bind buffer data 
    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, _ebos[0]);
    glBufferData(GL_ELEMENT_ARRAY_BUFFER, 12, elements, GL_STATIC_DRAW);

    //create vertex array object
    _vaos = new uint32[1];
    glGenVertexArrays(1, _vaos);
    glBindVertexArray(_vaos[0]);

    //bind vertex array buffer, bind buffer data
    glBindBuffer(GL_ARRAY_BUFFER, _vbos[0]);
    glBufferData(GL_ARRAY_BUFFER, 36, vertices, GL_STATIC_DRAW);

    //vertex attribute layout setting
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, NULL);
    glEnableVertexAttribArray(0);
    ...
    ...
    ...
```

我们创建了顶点属性数组、顶点索引数组、顶点缓冲对象（VBO）、索引缓冲对象（EBO/IBO-element buffer object）、顶点数组对象(VAO)，绑定并更新 gl buffer 数据。

创建了简单的 Shader Program：
```C++
    //create shader
    ShaderReadInfo shaders_info[] = {
        {std::string("Assets/Shaders/first_triangle.vert"), ShaderType::VERTEX_SHADER},
        {std::string("Assets/Shaders/first_triangle.frag"), ShaderType::FRAGMENT_SHADER}};

    ShaderManagerInst shaderMgr;
    _program = shaderMgr->ReadShaders(shaders_info, 2);
```

通过 lookAt 和 perspective 设定摄像机的位置、朝向以及视景体大小：
```C++
    //camera view setting: frustum and its position, orientation 
    glm::vec3 eye(0.0f, 0.0f, 10.0f);
    glm::vec3 up(0.0f, 1.0f, 0.0f);
    glm::vec3 center(0.0f, 0.0f, 0.0f);
    _view_mat = glm::lookAtRH(eye, center, up);

    _projection_mat = glm::perspective(glm::radians(45.0f), _viewport.AspectRatio(), 0.1f, 100.0f);

    //model matrix setting
    _model_mat = glm::mat4(1.0f);
    //scale model
    _model_mat = glm::scale(_model_mat, glm::vec3(0.5f, 0.5f, 0.5f));

    //get shader uniform location
    _model_mat_loc = glGetUniformLocation(_program->GetRes().id, "model");
    _view_mat_loc = glGetUniformLocation(_program->GetRes().id, "view");
    _projection_mat_loc = glGetUniformLocation(_program->GetRes().id, "projection");
```

RenderImpl 函数绘制三角形：
```C++
void TriangleView::RenderImpl()
{
    //render state setting
    glDisable(GL_CULL_FACE);
    glDisable(GL_DEPTH_TEST);

    //bind shader program
    ShaderProgramUse useProgram(_program);

    //shader uniform setting
    glUniformMatrix4fv(_model_mat_loc, 1, GL_FALSE, glm::value_ptr(_model_mat));
    glUniformMatrix4fv(_view_mat_loc, 1, GL_FALSE, glm::value_ptr(_view_mat));
    glUniformMatrix4fv(_projection_mat_loc, 1, GL_FALSE, glm::value_ptr(_projection_mat));

    //draw command use vertex array object
    glBindVertexArray(_vaos[0]);
    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, _ebos[0]);
    glDrawElements(GL_TRIANGLES, 3, GL_UNSIGNED_INT, NULL);
}
```

第一个三角形绘制如图：
<div align=center>
<img src="images/image1_1_4.png" width=400 />
<!-- ![这里写图片描述](https://raw.githubusercontent.com/wiki/microqq/TwinkleGraphics/images/image1_1_1.png) -->
<p align="center">图 1.1.4 </p>
</div>


### 参考文档
[refid_1_1_1]: https://learnopengl-cn.github.io/
[[1]. Joey de Vries，LearnOpenGL][refid_1_1_1]

[refid_1_1_2]: https://www.glfw.org/
[[2]. GLFW][refid_1_1_2]

[refid_1_1_3]: https://www.glfw.org/docs/latest/compile.html
[[3]. GLFW 编译][refid_1_1_3]

[refid_1_1_4]: http://glew.sourceforge.net/
[[4]. GLEW][refid_1_1_4]

[refid_1_1_5]: https://glm.g-truc.net/0.9.9/index.html
[[5]. GLM][refid_1_1_5]

[refid_1_1_6]: https://github.com/ocornut/imgui
[[6]. Dear ImGui][refid_1_1_6]



### 1.2 **基本几何体**
创建并渲染基础的几何形体——球体（目前实现包含三种创建渲染方法）、立方体、矩形、直线、曲线？、无限平面、曲面？等。

#### 1.2.1 **基于球坐标系生成球体**（https://zh.wikipedia.org/wiki/%E7%90%83%E5%BA%A7%E6%A8%99%E7%B3%BB）

#### 1.2.2 **立方体均匀细分生成球体**

#### 1.2.3 **基于 Icosahedron 生成球体**

#### 1.2.4 **矩形、立方体**

#### 1.2.5 **直线渲染**

#### 1.2.6 **贝塞尔曲线、B 样条曲线？**

#### 1.2.7 **无限平面**

#### 1.2.8 **曲面？**

#### 1.2.9 **发丝？**

### 参考文档

### 1.3 **纹理**
深度理解纹理、纹理坐标、纹理过滤、纹理采样、程序纹理生成等。

#### 1.3.1 **一维纹理**

#### 1.3.2 **二维纹理**

#### 1.3.3 **三维纹理**

#### 1.3.4 **立方体纹理**
可实现包括——立方体贴图、天空盒（天空穹）、环境纹理映射等。

#### 1.3.5 **程序纹理生成**

#### 1.3.6 **纹理空间**

#### 1.3.7 **生成法线贴图**

### 1.4 **Anti Aliasing**

#### 1.4.1 **什么是 Aliasing**

#### 1.4.2 **Anti Aliasing的方法**

### 参考文档
[refid_1_4_1]: https://www.beyond3d.com/content/articles/122/3
[[1]. Diving Into Anti-Aliasing - www.beyond3d.com][refid_1_4_1]

[refid_1_4_2]: https://thewiredshopper.com/anti-aliasing-explained/
[[2]. What is Anti-Aliasing - thewiredshopper.com][refid_1_4_2]

[refid_1_4_3]: https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem
[[3]. Nyquist–Shannon sampling theorem - Wiki][refid_1_4_3]

[refid_1_4_4]: https://en.wikipedia.org/wiki/Aliasing
[[4]. Aliasing - Wiki][refid_1_4_4]

[refid_1_4_5]: https://en.wikipedia.org/wiki/Anti-aliasing
[[5]. Anti-Aliasing - Wiki][refid_1_4_5]


### 1.5 **实时透明渲染**（可参考：https://zhuanlan.zhihu.com/p/49164063 及引文）

#### 1.5.1 **Alpha Blend**

#### 1.5.2 **OIT**


### 1.6 **光照和阴影**
基本的光源类型、光照模型（lambert、blinn-phong等）以及逐顶点和逐像素光照，以及阴影实现算法。

#### 1.6.1 **Ambient**

#### 1.6.2 **Lambert** 

#### 1.6.3 **Blinn-Phong**

#### 1.6.4 **Shadow Volume**

#### 1.6.5 **Classic Shadow Mapping**

#### 1.6.6 **LLSM**

#### 1.6.7 **CSM**

#### 1.6.8 **TSM**

### 1.7 **延迟渲染**
深入理解前向渲染和延迟渲染的区别，实现延迟渲染管线，对比前向渲染和延迟渲染在多光源、较大规模场景下的性能。



### 1.8 **环境遮挡**（AO）
环境遮挡的概念、环境遮挡的实现算法。


#### 1.8.1 **SSAO**

#### 1.8.2 **HBAO**

#### 1.8.3 **HDAO**


### 1.9 **PBR**
深入理解物理渲染。

#### 1.9.1 **BRDF**

#### 1.9.2 **BSDF**

#### 1.9.3 **次表面散射**（SSS）


### 1.10 **Image Based Effect**
运动模糊、景深等全屏效果。

### 1.11 **体素渲染**

### 1.12 **全局光照**

### 1.13 **三维重建**

### 1.14 **风格化渲染**
如卡通渲染风格、水墨渲染风格等。


## 2. **Twinkle RayTracing**


## 3. **编译、链接**
