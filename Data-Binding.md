# Overview
The toolkit has a basic form of data-binding that is embedded into the UI framework, but can also be used independently. As further reference to how it functions, this system is based off how Xamarin handles it's data-binding.

### Binding Context
In order for a class to be "bound to," it needs to inherit from `DataContext`. For any property that you want to "bind to", you need to include the `OnPropertyChanged` function inside of it's setter.

### Binder Functionality
In order for an object to "bind" to a `DataContext` it needs to inherit from `DataBinder`. You can assign the "data" to this using `SetContext(object).` In order for property changes to be handled you need to use `SetBinding` which matches a property change to unique functionality. There are several pre-built Binding classes, including `FuncBinding` which allows you to get a generic method. If you need further functionality you can simply inherit from `Binding`