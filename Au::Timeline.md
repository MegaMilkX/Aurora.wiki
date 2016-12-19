## Au::Timeline
Timeline class is used to build curves that represent value changing over time. By default no interpolation is present even for basic types. But you can always supply your own interpolator.

### Example usage:

```CPP
#include <aurora/timeline.h>

struct MyFloatInterpolator
{
    float operator()(const Keyframe<float>& first, const Keyframe<float>& second, unsigned int time)
    {
        return first.value;
    }
};

int main()
{
    Au::Timeline<float, MyFloatInterpolator> timeline;
    timeline[0] = 0.0f; // Sets a keyframe at 0
    timeline[100] = 56.0f;
    timeline.Evaluate(36); // Calculates a value for time of 36
}
```

### Interface:
```CPP
// Defines a keyframe with specified value at a timeslot
void Timeline::SetKey(unsigned int time, T value)
```

```CPP
// Removes a keyframe
void Timeline::ClearKey(unsigned int time)
```

```CPP
// Returns a keyframe at specified timeslot. Creates one if none present.
Keyframe<T>& Timeline::operator[](unsigned int time)
```

```CPP
// Calculates a value for specified time
T Timeline::Evaluate(unsigned int time)
```
