To develop a plugin implement the [Plugin Interface](https://github.com/Jan222333444/EasyContactForms/blob/main/PluginAPI/src/main/java/org/easycontactforms/api/PluginFactory.java) from the PluginAPI subproject

You also need to implement the [PluginFactory](https://github.com/Jan222333444/EasyContactForms/blob/main/PluginAPI/src/main/java/org/easycontactforms/api/PluginFactory.java) of this subproject and link it inside your implementation of the Plugin interface.

Last step is to add the file `org.easycontactforms.api.Plugin` with the full name of your Plugin implementation (including package path) inside the `resources/META-INF/services` directory of your Gradle or Maven project.

An example is given in the TestPlugin subproject.

