Let's start with a template:
```js
m_package([]); // This one doesn't need any packages
class Example extends Presentation {
  // Extend the Presentation class for an easier way to run the program
  constructor(img) {
    super(img);
  }
  async run() {
    this.scene_A(); // Run the main scene (scene_A)
  }
  async scene_A() {
    var img = this.img; // Set the this.img (Image) to a local variable
    setGCTX(img); // Set the global context to the local one
    img.rect(
      1,
      1,
      5,
      5,
      new ColorDetails("#0000ff", "#000000"),
      new Properties(0.1)
    ); // rectangle at x:1,y:1, with a width and height of 5, a border of blue, filled with black, and a stroke width of 0.1 units
  }
}
var p; // Debugging purposes for if something is NaN or an error
const run = async () => {
  // async runner for async purposes
  p = new Example(new Image("canv", 2000, 2000)); // Instantiate a new Image from the canvas id and then instantiate the class above with the Image.
};
run(); // Run it!
```
This is a basic program. 
Seems long, but it is made to be relatively understandable, once you understand the notation.
## Useful things
Let's go over some basic classes & functions you'll definitely need.
### m_package
Include packages here, via their variable name in the source code.
Say you wanted to include the `media` library to add an image or something, you could use this at the start of your code:
```js
m_package([media]);
```
That's all it does.
The `m_<functionname>` notation is generally used for global functions.
### ColorDetails
Specifies a color. The arguments are foreground and background respectively in hex color notation.
### Properties
Used in almost every drawing function. All it does for now is the one argument specifies a stroke/border width.
### setGCTX
Used to set the global 2DRenderingContext variable.
All you have to do is specify the Image class that you created for the canvas.