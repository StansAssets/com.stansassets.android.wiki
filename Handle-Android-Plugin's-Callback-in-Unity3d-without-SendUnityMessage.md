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

    public static void modelCallbackSample(final IUnityCallback callback) {
        CallbackDataSample dataSample = new CallbackDataSample();

        dataSample.m_StringData = "My String data";
        dataSample.m_IntData = 100;

        UnityBridge.registerMessageHandler();
        UnityBridge.sendCallback(callback, dataSample);
    }
}
```

Now let's create the same `CallbackDataSample` model on the C# Unity side. The plugin uses Unity [JSONUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html) under the hood, so make sure the model is serializable. 

```csharp
[Serializable]
public class CallbackDataSample
{
    [SerializeField]
    string m_StringData = default;

    [SerializeField]
    int m_IntData = default;

    public int IntData => m_IntData;
    public string StringData => m_StringData;
}
```

The last step is to call `ModelCallbackSample` method from the `CallbackSample` java class.

```csharp
public static class CallbackSample
{
    const string k_FullJavaClassName = "com.stansassets.android.samples.CallbackSample";

    public static void ModelCallbackSample(int x, int y, string name, Action<CallbackDataSample> callback)
    {
        var requestBuilder = new JavaRequestBuilder(k_FullJavaClassName, nameof(ModelCallbackSample));
        requestBuilder.AddArgument(x);
        requestBuilder.AddArgument(y);
        requestBuilder.AddArgument(name);
        requestBuilder.AddAction(callback);
        requestBuilder.Invoke();
    }
}
```
