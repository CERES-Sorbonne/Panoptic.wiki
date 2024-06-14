# Motivations
Plugins allow the integration of personal processing needs into Panoptic. The current image classification functions are implemented in the `panoptic-faiss-plugin`. The plugins are written in Python and executed in the backend. The user can call plugin functions from the UI with action buttons. It is also possible to react to instance import events.

# Writing a Plugin
### Getting Started
The folder `panoptic/plugins/PluginBase` can be used as a template for a new plugin. In this guide we will explain the example below which is very similar to the `PluginBase`but reduced to make it more readable

A valid plugin is a folder containing an `__init__.py` file declaring `plugin_class`.

```python
# __init__.py

class TestParams(BaseModel):  
    base_text: str = None  
    base_number: int = 0  
    base_floating: float = 2.4  
    base_prop: PropertyId = 1  
  
  
class PluginExample(APlugin):  
    def __init__(self, project: PluginProjectInterface, plugin_path: str):  
        super().__init__(name='PluginExample1', project, plugin_path)  
        self.params = TestParams()  
  
        self.add_action_easy(self.my_function, ['group'])  
  
    async def my_function(self, context: ActionContext, nb: int):  
		# custom code ...
		print(nb)
		clusters = []
		return ActionResult(groups=clusters)

plugin_class = PluginExample
```

### Step-by-Step Guide
#### Extend APlugin
Every plugin class must extend the APlugin abstract class. It provides utility functions to make the integration of custom functions into the Action API easier
```python
class PluginExample(APlugin):
	pass
```

#### Define Unique Name
The `APlugin`constructor needs an unique name to avoid any conflicts later.
```python
class PluginExample(APlugin):
	def __init__(self, project: PluginProjectInterface, plugin_path: str): 
		super().__init__(name='PluginExample1', project, plugin_path)  
```

#### Define Plugin Parameters
If your plugin needs user-configurable variables, you can define them in a `BaseModel` class and set them on the `self.params` variable. Possible types are: `str`, `int`, `float`, `PropertyId`. The fields of the `self.params` variable are configurable in the UI through the settings modal.
```python
class ExampleParams(BaseModel):  
    base_text: str = None  
    base_number: int = 0  
    base_floating: float = 2.4  
    base_prop: PropertyId = 1

# in plugin constructor
self.params = ExampleParams()
```

#### Define Function
Functions need to be compatible with panoptic Actions. Every function takes an `ActionContext`as the first argument. It is possible to add more arguments to be shown in the UI as long as the types are the following: `str`, `int`, `float`, `PropertyId`. Default values in the function signature are supported. The return type must always be an `ActionResult`.

In this example the function will receive the default panoptic data with the `ActionContext`and a `nb`parameter that will be shown in the UI. In this case an `int`type will have a number input.
```python
def my_function(ctx: ActionContext, nb: int):
	# custom code ...
	print(nb)
	clusters = []
	return ActionResult(groups=clusters)
```
#### Register Function
The plugin class has a utility function to register our code as an Action. Every Action can select multiple hooks to notify the UI where it makes sense to use it: `group`, `find`, `execute`. In this example, we use the `group` hook for clustering functions.
```python
# in constructor
# add function to available actions with hook 'group'
self.add_action_easy(my_function, ['group'])
```

#### Add To Panoptic
Finally, add the new plugin folder path to Panoptic from the homepage and load any project. After the plugin finishes loading, the Action should be available.

### Class Description
#### ActionContext
The `ActionContext` gives information about the context in which the Action is called. Currently, two fields are supported:

- `instance_ids`: contains a selection of instances that should be used.
- `property_ids`: list of visible property IDs in the current tab.

The Action can choose to use these values or not.

#### ActionResult
The `ActionResult`class gives an unified way of communicating back to the frontend.
```python
class ActionResult:  
    instances: Group = None  
    groups: list[Group] = None  
    datas: list[dict] = None  
    urls: list[str] = None  
    commit: DbCommit = None  
    errors: list[ActionError] = None
```
- `instances`: group of instances.
- `groups`: list of groups.
- `datas`: custom data to be shown in the UI.
- `urls`: list of URLs to open.
- `commit`: updated database state if the function changed values.
- `errors`: list of errors to be shown in the UI.

Actions on the `group` hook are expected to return an `ActionResult` with the `groups` value set. Actions on the `find` hook are expected to return an `ActionResult` with the `instances` value set.

#### Group
The `Group` interface allows multiple ways of describing a group of instances.
```python
class Group:  
    ids: list[int] = None  
    sha1s: list[str] = None  
    scores: list[int] = None  
    score: int = None  
    name: str = None
```
- `ids`list of instance ids. If used the `sha1s`field should be `None`
- `sha1s`list of image SHA1s. If used the `ids`field should be `None`
- `scores`list of scores for each element in the group. Expected to be `None`or an array of length equal to `ids`or `sha1s`.
- `score`score of the group
- `name`name of the group
#### ActionError
The `ActionError`class allows to define error messages to be shown in the UI
```python
class ActionError:  
    name: str  
    message: str = ""  
    trace: str = None
```
- `name`: name/type of the error.
- `message`: message to be shown, should help the user resolve errors.
- `trace`: used by Panoptic to show the stack trace after unexpected errors.

### Manipulating Data
To avoid any data corruption during data manipulation, plugins should use the `PluginProjectInterface`. The `APlugin` base class makes it available on `self.project`.

#### Data Types
From the plugin, you can access different data types:

- `Folder`: folders that are imported by Panoptic.
- `Instance`: an instance of an image. One image can have multiple instances.
- `Property`: a property that can be set for every instance.
- `Tag`: tag used for `multi_tags`, `tag` property types.
- `InstanceValue`: a property value set to an instance `(property, instance)`.
- `ImageValue`: a property value set to an image `(property, sha1)`.
- `Vector`: vector representation of an image.

Panoptic offers functions to store different vectors and select default vectors in the UI. The vectors themselves are computed by ML plugins.
#### Reading
Reading data from the database is straightforward with the project interface. For each type, there is a getter function.

```
get_folders(self)
get_instances(self, ids: list[int] = None, sha1s: list[str] = None)
get_properties(self, ids: list[int] = None, computed=False)
get_tags(self, ids: list[int] = None, property_ids: list[int] = None)
get_instance_property_values(self, property_ids: list[int] = None, instance_ids: list[int] = None)
get_instance_property_values_from_keys(self, keys: list[InstancePropertyValue])
get_image_property_values(self, property_ids: list[int] = None, sha1s: list[str] = None)
get_image_property_values_from_keys(self, keys: list[ImagePropertyValueKey])
get_vectors(self, source: str, type_: str, sha1s: list[str] = None)
get_default_vectors(self, sha1s: list[str] = None)
```

#### Writing
While it is possible to read everything from the database, the project interface doesn't allow writing to every table. Folders are managed by the import routine and should not be modified by plugins (though this could change if needed).

##### Vectors
One common plugin usage is to add ML-driven classifications to Panoptic. ML models rely on computing vectors and using them later for computation. Panoptic includes a vector management system. Each vector is indexed with the help of a `source`, `type`, and `sha1`.

The code below shows how to create a vector and add it to the database.
```python
# inside plugin function
vector = Vector(self.name, vector_type, sha1, vector_data)  
res = await self.project.add_vector(vector)
```
The `vector_type` is used as a key to separate different vectors from the same plugin. For example, if a plugin computes CLIP vectors and YOLOv5 vectors.

##### Properties, Tags, Values
Another use for plugins is to generate property values. To make changes to objects of type `Property`, `Tag`, `InstanceValue`, or `ImageValue`, a `DbCommit` must be used.

A `DbCommit` allows deletion and creation/update of values with automatic support for undo/redo functions. It also serves to notify the UI of the latest data changes. Here is an example:
```python
# inside plugin function
commit = DbCommit()
commit.empty_instance_values = [InstancePropertyKey(1, 4)]
await self.project.do(commit)
```
This commit will delete the property value on the instance `(id == 4)` for the property `(id == 1)`. Calling undo from the UI will automatically reverse the database change. If you don't want to put the database change into the undo queue, you can use the `apply_commit` function instead of `do`.

To create new properties and tags and set property values in the same commit, Panoptic provides utility functions:
```
create_property(self, name: str, type_: PropertyType, mode: PropertyMode)
create_tag(self, property_id: int, value: str, parent_ids: list[int] = None, color=-1)
```
Both functions create a new valid object with a temporary ID `(id < 0)`. It is then possible to create instance values referencing the temporary property ID.
```python
# prop.id < 0
prop = self.project.create_property('name', PropertyType.string, PropertyMode.id)
value = InstanceValue(prop.id, my_instance.id)
commit.properties = [prop]
commit.instance_values = [value]
await self.project.do(commit)
# prop.id > 0
# after applying change all ids are valid database ids
return ActionResult(commit=commit)
```
If you commit some change in your plugin function, don't forget to send it to the UI in the `ActionResult`.