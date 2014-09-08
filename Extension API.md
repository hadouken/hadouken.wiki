# Extension types
There are currently two types of extensions in Hadouken, notifiers and plugins. All extensions can declare dependencies on built in common components, or even declare components of their own. Dependencies are resolved at runtime.

## Notifiers
Notifiers are specialized extensions which can be used to push information about events - such as sending an e-mail upon completion of a torrent.

## Plugins
Plugins are loaded upon starting Hadouken and unloaded when stopping. They run in the background and can provide various services, such as RSS monitoring, folder monitoring or really any other kind of service.

# Creating a notifier
To create a simple notifier, add a new project to the `Extensions` folder in the Hadouken solution and name it `Hadouken.Extensions.<YourNotifierName>`.

## The notifier class
Add a new class to the project and name it `<YourNotifierName>Notifier`. For example, a simple notifier which writes a row to a text file for each notification received could look like this,

```csharp
[Extension("notifier.sample")]
public class SampleNotifier : INotifier
{
    public void Notify(Notification notification)
    {
        File.AppendAllText("C:\Notifications.txt", string.Format("{0}: {1}", notification.Title, notification.Message);
    }
}
```

## Making Hadouken load the extension
Add a reference to your notifier project from the `Hadouken` project. Upon starting, Hadouken will search the current directory for assemblies containing extensions.