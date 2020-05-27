## Import inner classes

Instead of:
```
someClass.innerClass.methodCall();
```
Favor:

```
import someClass.innerClass;

innerClass.methodCall();
```

