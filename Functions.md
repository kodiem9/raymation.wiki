# TextureXML struct
```cpp
TextureXML();
void PlayAnimation(const float &deltaTime, const bool &once = false);
bool IsAnimationFinished() const;
void SetState(const std::string &state);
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

`SetState` sets the state (name) of the animation and sets the last frame behind the scenes.

`SetFrame` sets the frame of the animation.

`SetDelay` sets the delay after finishing the animation before playing it again

`SetFPS` sets the fps and sets the delay between each frame behind the scenes.

`SetFlip` flips the texture if one of the parameters is true *(vertically and/or horizontally)*

`UpdateTexture` updates the texture (the frame, horizontal flip and vertical flip)

`UpdatePosition` updates the position of the texture.

`UpdateOrigin` updates the origin of the texture.

`Draw` draws the texture.

# LoadXML
```cpp
void LoadXML(const std::string &path, TextureXML &texture)
```
It accepts the path and the TextureXML. If in the xml file there is an animation named `animTest0002` the string and number will be separated. The animation name will be `animTest` and the set frame will be `2`. Like that the frame gets all the necessary data (x, y, width, height, frameX, frameY) and sets it to the correct animation name and frame.

*(THE ANIMATION NAME CAN'T ACCEPT NUMBERS AT THE MOMENT. IT WILL MOST LIKELY BREAK THE PROGRAM)*

Example:
```cpp
TextureXML anim;
bool run = true;

anim.SetState("testOne");
anim.SetFrame(0);
anim.SetFPS(24);

LoadXML("path/to/file/file.xml", anim);

while (run) {
  anim.PlayAnimation(0.0f, true);

  if (anim.IsAnimationFinished()) {
    run = false;
  }

  anim.UpdateTexture();
}
```