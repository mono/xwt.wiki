Here is some simple code to place a VBox in a window, and add some labels to it.

```C#
class MainWindow : Window
{
  VBox topPanel;
  public MainWindow() {
            this.Content = topPanel = new VBox();

            topPanel.PackStart(new Label("First Label"));
            topPanel.PackStart(new Label("Second Label"));            
        }
}
```

#### PackStart() / PackEnd()

Imagine there are two stacks of child elements in the box. One is starting from the start and growing towards the end. One starting from the end and growing towards the start. When you use PackStart you add to the stack growing from the start and when you use PackEnd you add to the stack growing from the end.

