## Au::Timeline
Timeline class is used to build curves that represent value changing over time. By default no interpolation is present even for basic types. But you can always supply your own interpolator.

### Example usage:

```CPP
struct MyFloatInterpolator
{
    float operator()(const Keyframe<float>& first, const Keyframe<float>& second, unsigned int time)
    {
        return first.value;
    }
};

Au::Timeline<float, MyFloatInterpolator> timeline;
timeline[0] = 0.0f; // Sets a keyframe at 0
timeline[100] = 56.0f;
timeline.Evaluate(36); // Calculates a value for time of 36
```

### Interface:
```CPP
void Timeline::SetKey(unsigned int time, T value)
```

Defines a keyframe with specified value at a timeslot
```CPP
void Timeline::ClearKey(unsigned int time)
```

Removes a keyframe
```CPP
Keyframe<T>& Timeline::operator[](unsigned int time)
```

Returns a keyframe at specified timeslot. Creates one if none present.
```CPP
T Timeline::Evaluate(unsigned int time)
```

Calculates a value for specified time