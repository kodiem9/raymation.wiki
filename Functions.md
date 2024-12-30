# TextureXML struct
```cpp
TextureXML();
void PlayAnimation(const float &deltaTime, const bool &once = false);
bool IsAnimationFinished() const;
void SetName(const std::string &state);
void SetFrame(const uint16_t &frame);
void SetDelay(const float &delay);
void SetFPS(const uint16_t &fps);
void SetFlip(const bool &horizontal, const bool &vertical);
void UpdateTexture();                                                 // Updates the texture "source"
void UpdatePosition(const Vector2 &position);                         // Updates the texture "dest"
void UpdateOrigin(const Vector2 &vector);                             // Updates the texture "origin"
void Draw(const Texture2D &texture) const;
```

`TextureXML` is a constructor.

`PlayAnimation` plays the animation. If the second parameter is true, the animation only plays once.

`IsAnimationFinished` checks if an animation has finished *(it's only useful if you play an animation only once)*

`SetName` sets the name of the animation and sets the last frame behind the scenes.

`SetFrame` *(WILL BE DOCUMENTED SOON)*

`SetDelay` *(WILL BE DOCUMENTED SOON)*

`SetFPS` sets the fps and sets the delay between each frame behind the scenes.

`SetFlip` flips the texture if one of the parameters is true *(vertically and/or horizontally)*

`UpdateTexture` *(WILL BE DOCUMENTED SOON)*

`UpdatePosition` *(WILL BE DOCUMENTED SOON)*

`UpdateOrigin` *(WILL BE DOCUMENTED SOON)*

`Draw` *(WILL BE DOCUMENTED SOON)*

# LoadXML
*(WILL BE DOCUMENTED SOON)*