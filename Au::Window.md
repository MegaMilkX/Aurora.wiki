Windows platforms only.

This class will create a windows window immediately on construction. To make it visible use Window::Show() function.
On object destruction the window will be destroyed. Hence this class is non-copyable to avoid possible confusion.

To handle windows events you should call a static Au::Window::PollMessages(). Otherwise your window will stay frozen.

### Example:
```CPP
#include <aurora/window.h>

int main()
{
    Au::Window window;
    window.Show();
    while(!window.Destroyed())
    {
        Au::Window::PollMessages();
    }
}