Some scenarios require you maintain custom settings for users in your app.

You can use the _IProfileManager_ service to get a user profile, and then update and retrieve custom settings.

1) Declare a model for your settings.

```c#
public struct MySetting {
   public bool IsAvailable { get; set; }
}
```

2) Inject the _IProfileManager_ service.

```c#
public class MyClass {
    private readonly IProfileManager _profileManager;
    public MyClass(IProfileManager profileManager) {
        _profileManager = profileManager;
    }
}
```

3) Use the Get() method to get the user profile, and the Set() and Get() methods to update settings and retrieve them.

```c#
public class MyClass {
    ...
    public void Update() {
        var profile = _profileManager.Get(aUserId);
        profile.Set(new MySettings {
            IsAvailable = true
        });
        _profileManager.Persist(profile);
         ...
        var settings = profile.Get<MySettings>();
        Console.Write(settings.IsAvailable);
    }
}
```

> Note that settings model can include non-primitive properties, such as an array, dictionary.
