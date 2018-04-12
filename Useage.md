Notes
------------------------------
The SdkWrapper is a singleton.
Actions are not executed until Execute is called

Example
------------------------------
Example code to demonstrate how to perform a forward flip;

```cs
int main()
{
   SdkWrapper.Instance.BaseActions().TakeOff().Execute();
   SdkWrapper.Instance.FlipActions().FlipForward().Execute();
   SdkWrapper.Instance.BaseActions().TakeOff().Execute();
   SdkWrapper.Instance.Shutdown();
}
```