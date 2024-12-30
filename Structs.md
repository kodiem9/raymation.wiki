# FullTexture
This is a pre-made texture structure with everything you need to get started with animating textures in raylib!

*(REMEMBER THAT IT DOESN'T CONTAIN AN ACTUAL TEXTURE (Texture2D))*
```cpp
struct FullTexture {
    Rectangle source;
    Rectangle dest;
    Vector2 origin;
    Color color;
    float rotate;
};
```

# FrameXML
This holds all the information needed to correctly position and offset each frame from a .xml file.
```cpp
struct FrameXML {
    float x;
    float y;
    float width;
    float height;
    int16_t frameX;
    int16_t frameY;
};
```

# PropertiesXML (might get removed in the future)
Properties you can edit freely. The rest need to be edited with functions.
```cpp
struct PropertiesXML {
    float endDelay;         // Delay after playing the animation
    uint16_t frame;         // Current frame of the animation
    bool reverse;           // Should the animation play in reverse?
};
```

# TextureXML
This is what you need if you want to add animations that depend on the .xml file.

The **animation** holds all the positions and offsets of each individual frame. First you have to type the name of the animation and then a frame. After that you'll get to **FrameXML** that is mentioned at the top.

This structure already consists of properties and the full texture *(REMEMBER THAT IT DOESN'T CONTAIN AN ACTUAL TEXTURE (Texture2D))*

*(THE REST WILL BE DOCUMENTED SOON)*
```cpp
struct TextureXML {
    // Even though it is named TextureXML, it does not contain a texture! You have to seperately have a Texture2D!
    std::unordered_map<std::string, std::vector<FrameXML>> animation;
    FullTexture texture;
    PropertiesXML properties;

    // Functions will be in the "functions" page

private:
    std::string name;
    float tick;
    float delay;
    uint16_t fps;
    uint16_t lastFrame;
    bool flipH, flipV;
    bool animationFinished;
    bool updateFrame;
};
```