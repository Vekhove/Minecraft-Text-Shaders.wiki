Now that you've created a resource pack, you can start editing it!

Feel free to edit the .json or .fsh file, but this guide will mostly focus on the .vsh file for now.

### The Shader
At the top of the shader file, before `void main()`, you can see a bunch of variables. <br/>
A quick explanation: <br/>
`in` variables are passed in from Minecraft to the shader, specific to this shader. The `Position`, obviously, defines the position of the vertices. The `Color`, again, obviously, defines the colour.
You probably won't need to touch the `UV`s, but a UV is 2D coordinate on a texture. For example the letter 'A' in the default ascii.png is at 8, 32.
`uniform` variables are available, and have the same value, in all shader files. We'll probably use a few of these.
`out` variables are passed from the shader to the game. These are the things that we will be editing!

This is the main function in the shader, and the function you'll be playing with all the time.
This defines what happens in the shader.
I'll explain each line quickly.
```vsh
void main() {
    // 'Mat', short for matrix, can be a little confusing. You can think of these as positions.
    gl_Position = ProjMat * ModelViewMat * vec4(Position, 1.0);

    vertexDistance = fog_distance(ModelViewMat, IViewRotMat * Position, FogShape);
    vertexColor = Color * texelFetch(Sampler2, UV2 / 16, 0);
    texCoord0 = UV0;
}
```

