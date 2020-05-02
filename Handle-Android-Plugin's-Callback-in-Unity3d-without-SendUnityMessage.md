When using SendUnityMessage you have to make sure that `GameObject` with a specific name exists and make sure you have the right script attached to it.
The dev kit enables you to pass the [C# Action](https://docs.microsoft.com/en-us/dotnet/api/system.action-1?view=netcore-3.1) as a function parameter. See the sample below.

Let's say we have this `CallbackSample` class on Java side:

```java
package com.stansassets.android.samples;

import com.stansassets.android.IUnityCallback;
import com.stansassets.android.UnityBridge;

public class CallbackSample {

    public static class CallbackDataSample {
        String m_StringData;
        int m_IntData;
    }

    public static void ModelCallbackSample(final IUnityCallback callback) {
        CallbackDataSample dataSample = new CallbackDataSample();

        dataSample.m_StringData = "My String data";
        dataSample.m_IntData = 100;

        UnityBridge.sendCallback(callback, dataSample);
    }
}
```

Now let's create the same `CallbackDataSample` model on the C# Unity side. The plugin uses Unity [JSONUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html) under the hood, so make sure the model is serializable. 

The last step is to call `ModelCallbackSample` method from the `CallbackSample` java class.



