# 使用WebGL绘制图形

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @samhu1989-->
<!--Designer: @shi-yang-2012-->
<!--Tester: @yhl0101-->
<!--Adviser: @ge-yafang-->

## 场景介绍

WebGL（Web Graphics Library）是一种基于OpenGL ES的图形API，可以使用GPU加速渲染2D和3D图形。本文介绍如何使用WebGL在Canvas组件上绘制2D图形。更多信息请参考[WebGL™标准](https://registry.khronos.org/webgl/specs/latest/1.0/)。

> **说明：**
>
> 本示例使用FA模型和兼容JS的类Web开发范式。

## 基本概念

### 着色器程序

将缓冲区中的数据推送到着色器中还需涉及“着色器程序”，一个负责关联着色器和缓冲区的JavaScript对象。一个WebGLProgram对象由两个编译过后的WebGLShader组成，即顶点着色器和片元着色器（均由GLSL语言所写）。

### 着色器

着色器可以理解为运行在显卡中的指令和数据。在WebGL中，着色器是用OpenGL ES着色语言（GLSL）编写的。

完整的着色器包括顶点着色器和片元着色器。顶点着色器和片元着色器的交互则涉及到图片光栅化。

- 顶点着色器：最基本的任务是接收三维空间中点的坐标，将其处理为二维空间中的坐标并输出。

- 片元着色器：最基本的任务是对需要处理的屏幕上的每个像素输出一个颜色值。

### 图片光栅化

将顶点着色器输出的二维空间中的点坐标，转化为需要处理的像素并传递给片元着色器的过程。

### 帧缓冲区对象

帧缓冲区对象为绘图缓冲区提供替代呈现目标。它们是颜色、深度和模板缓冲区的集合，通常用于渲染图像。

### 纹理

纹理是一种图像，可以应用到3D模型的表面上。WebGL中的纹理有许多属性，包括宽度、高度、格式和类型。使用纹理时，先将纹理对象绑定到当前活动的纹理单元，再上传纹理数据。

## 变量与接口说明

### 变量类型

| 类型         | 对应Web IDL类型         | 描述                                                         |
| ------------ | -------------------- | ------------------------------------------------------------ |
| GLenum     | unsigned long     | 用于枚举。        |
| GLboolean  | boolean            | true或者false。 |
| GLbitfield | unsigned long      | 无符号整数，可以包含多个位标志。每个位标志都代表一个特定的选项。|
| GLbyte     | byte               | 纹理八位（一个字节），2的补码表示的有符号整数。                |
| GLshort    | short              | 16位2的补码表示的有符号整数。                             |
| GLint      | long               | 32位2的补码表示的有符号整数。                           |
| GLsizei    | long               | 用于描述尺寸，例如绘图缓冲区（drawing buffer）的宽度和高度。      |
| GLintptr   | long long          | 用来表示指针的特殊类型，通常用于指定缓冲区对象的偏移量。       |
| GLsizeiptr | long long          | 用来表示指针的特殊类型，通常用于指定缓冲区对象的大小。         |
| GLubyte    | octet              | 八位（一个字节）2的补码表示的无符号整数。                 |
| GLushort   | unsigned short     | 16位2的补码表示的无符号整数。                          |
| GLuint    | unsigned long     | 32位2的补码表示的无符号整数。                        |
| GLfloat   | unrestricted float | 符合IEEE 754标准的32位单精度浮点数。                             |
| GLclampf   | unrestricted float | 符合IEEE 754标准的32位单精度浮点数，取值范围由具体接口限定。                                      |

### 接口说明

| 接口名                                                       | 描述                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------ |
| canvas.getContext(type: "webgl", options?: WebGLContextAttributes): WebGLRenderingContext | 获取Canvas的WebGL渲染上下文。 |
| webgl.createBuffer(): WebGLBuffer \| null                    | 创建与初始化WebGL数据缓冲区。                          |
| webgl.bindBuffer(target: GLenum, buffer: WebGLBuffer \| null): void | 将WebGL数据缓冲区与目标进行绑定。                      |
| webgl.bufferData(target: GLenum, data: BufferSource \| null, usage: GLenum): void | 创建并初始化WebGL的数据存储区。                        |
| webgl.getAttribLocation(program: WebGLProgram, name: string): GLint | 从给定WebGL着色器程序中获取着色器中attribute变量的地址。 |
| webgl.vertexAttribPointer(index: GLuint, size: GLint, type: GLenum, normalized: GLboolean, stride: GLsizei, offset: GLintptr): void | 将缓冲区对象分配给变量。                               |
| webgl.enableVertexAttribArray(index: GLuint): void           | 连接变量与分配给它的缓冲区对象。                       |
| webgl.viewport(x: GLint, y: GLint, width: GLsizei, height: GLsizei): void | 设置视口的位置和大小。 |
| webgl.clearColor(red: GLclampf, green: GLclampf, blue: GLclampf, alpha: GLclampf): void | 设置清空颜色缓冲区时使用的颜色。                         |
| webgl.clear(mask: GLbitfield): void                          | 清空Canvas。                                   |
| webgl.drawArrays(mode: GLenum, first: GLint, count: GLsizei): void | 执行数据绘制。                                         |
| webgl.flush(): void                                          | 提交待执行的绘制命令。                            |
| webgl.createProgram(): WebGLProgram \| null                  | 创建着色器程序对象。                                   |

## 开发步骤

下面以绘制彩色正方形为例。点击“Draw Square”按钮后，画布中央会显示一个静态的渐变正方形。示例直接使用裁剪空间坐标，无需安装矩阵运算库。

在FA模型的JS工程中，以默认页面`pages/index/index`为例，将以下代码分别写入`entry/src/main/js/default/pages/index/`目录下的三个同名页面文件。确保`entry/src/main/config.json`中对应JS组件的`pages`列表包含`pages/index/index`。

1. 在`index.hml`中创建画布、状态文本和按钮。

   使用`ref="canvas1"`标识画布。按钮的`onclick`事件绑定到页面的`main`方法，状态文本通过`status`显示绘制结果或错误信息。

   ```hml
   <div class="page">
     <text class="title">WebGL Gradient Square</text>
     <canvas ref="canvas1" class="canvas"></canvas>
     <text class="status">{{status}}</text>
     <button class="draw" value="Draw Square" onclick="main"></button>
   </div>
   ```

2. 在`index.css`中设置页面布局。

   页面容器占满可用区域，子组件水平和垂直居中。竖屏时画布宽度为容器宽度的86%，高度为容器高度的46%。横屏时通过媒体查询调整画布、文字和按钮的尺寸。

   ```css
   .page {
     width: 100%;
     height: 100%;
     flex-direction: column;
     align-items: center;
     justify-content: center;
     background-color: #111827;
   }
   .title {
     color: #ffffff;
     font-size: 22px;
     margin-bottom: 20px;
   }
   .canvas {
     width: 86%;
     height: 46%;
     background-color: #000000;
   }
   .status {
     width: 90%;
     text-align: center;
     color: #cbd5e1;
     font-size: 14px;
     margin-top: 18px;
     margin-bottom: 18px;
   }
   .draw {
     background-color: #5eead4;
     text-color: #102735;
     width: 58%;
     height: 44px;
     font-size: 16px;
   }

   @media screen and (orientation: landscape) {
     .title {
       font-size: 14px;
       margin-bottom: 5px;
     }
     .canvas {
       width: 48%;
       height: 52%;
     }
     .status {
       font-size: 10px;
       margin-top: 4px;
       margin-bottom: 4px;
     }
     .draw {
       width: 35%;
       height: 24px;
       font-size: 11px;
     }
   }
   ```

3. 在`index.js`中实现绘制逻辑。

   - 点击按钮时，`main()`通过`this.$refs.canvas1`获取画布，调用`getContext('webgl')`获取WebGL上下文，再调用`drawSquare()`绘制正方形。
   - `drawSquare()`调用`compile()`分别编译顶点着色器和片元着色器，并将两者链接为着色器程序。顶点着色器将顶点位置写入`gl_Position`，并将顶点的横、纵坐标分别从[-1, 1]映射到[0, 1]，将结果存入`vUV`。片元着色器根据插值后的`vUV`计算渐变颜色。
   - 将左上、左下、右上、右下四个顶点的坐标写入缓冲区，通过`vertexAttribPointer()`指定每个顶点包含两个浮点数，并启用顶点属性`aPosition`。
   - 取绘图缓冲区宽高中较小值的86%作为正方形边长，调用`viewport()`设置居中的正方形视口，避免图形随画布宽高比变化而拉伸。
   - 将画布清为黑色，调用`drawArrays()`以`TRIANGLE_STRIP`模式绘制两个共用一条边的三角形，组成正方形。提交绘制命令后释放缓冲区和着色器程序。

   ```js
   const vertexSource = `
     attribute vec2 aPosition;
     varying mediump vec2 vUV;
     void main() {
       gl_Position = vec4(aPosition, 0.0, 1.0);
       vUV = aPosition * 0.5 + 0.5;
     }
   `;

   const fragmentSource = `
     precision mediump float;
     varying mediump vec2 vUV;
     void main() {
       float blue = mix(1.0 - vUV.x, vUV.x, vUV.y);
       gl_FragColor = vec4(vUV.y, vUV.x, blue, 1.0);
     }
   `;

   function compile(gl, type, source) {
     const shader = gl.createShader(type);
     if (!shader) {
       throw new Error('Could not create the shader.');
     }
     gl.shaderSource(shader, source);
     gl.compileShader(shader);
     if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
       const log = gl.getShaderInfoLog(shader);
       gl.deleteShader(shader);
       throw new Error('Shader compilation failed: ' + log);
     }
     return shader;
   }

   function drawSquare(gl) {
     const program = gl.createProgram();
     if (!program) {
       throw new Error('Could not create the shader program.');
     }
     let buffer;
     try {
       for (const shader of [
         [gl.VERTEX_SHADER, vertexSource],
         [gl.FRAGMENT_SHADER, fragmentSource]
       ]) {
         const part = compile(gl, shader[0], shader[1]);
         gl.attachShader(program, part);
         gl.deleteShader(part);
       }
       gl.linkProgram(program);
       if (!gl.getProgramParameter(program, gl.LINK_STATUS)) {
         throw new Error('Program link failed: ' + gl.getProgramInfoLog(program));
       }
       gl.useProgram(program);

       // Vertex order: top left, bottom left, top right, bottom right.
       const vertices = new Float32Array([-1, 1, -1, -1, 1, 1, 1, -1]);
       buffer = gl.createBuffer();
       if (!buffer) {
         throw new Error('Could not create the vertex buffer.');
       }
       gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
       gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW);
       const position = gl.getAttribLocation(program, 'aPosition');
       gl.vertexAttribPointer(position, 2, gl.FLOAT, false, 0, 0);
       gl.enableVertexAttribArray(position);

       const width = gl.drawingBufferWidth;
       const height = gl.drawingBufferHeight;
       const size = Math.floor(Math.min(width, height) * 0.86);
       if (!size) {
         throw new Error('Invalid Canvas size.');
       }
       gl.viewport(Math.floor((width - size) / 2), Math.floor((height - size) / 2), size, size);
       gl.clearColor(0, 0, 0, 1);
       gl.clear(gl.COLOR_BUFFER_BIT);
       gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
       gl.flush();
       const error = gl.getError();
       if (error !== gl.NO_ERROR) {
         throw new Error('WebGL error: ' + error);
       }
     } finally {
       if (buffer) {
         gl.deleteBuffer(buffer);
       }
       gl.useProgram(null);
       gl.deleteProgram(program);
     }
   }

   export default {
     data: {
       status: 'Tap Draw Square to start.'
     },
     main() {
       try {
         const gl = this.$refs.canvas1.getContext('webgl', { preserveDrawingBuffer: true });
         if (!gl) {
           throw new Error('Could not get the WebGL context.');
         }
         drawSquare(gl);
         this.status = 'Square drawn. 4 vertices, 2 triangles.';
         console.info('[WebGLSquare] ' + this.status);
       } catch (error) {
         this.status = String(error);
         console.error('[WebGLSquare] ' + this.status);
       }
     }
   };
   ```

4. 在支持WebGL的设备上运行示例，点击“Draw Square”按钮。

   绘制成功后，按钮上方显示“Square drawn. 4 vertices, 2 triangles.”。正方形的左上角、右上角、左下角和右下角分别为红色、白色、蓝色和绿色。若绘制失败，可查看页面上的错误信息，或在hilog中搜索`WebGLSquare`。

   画布效果如下图所示。

   ![黑色画布中央的渐变正方形](figures/square.png)
