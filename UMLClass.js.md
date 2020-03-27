## Instances
All active UMLClass's in a session are stored in the map `UMLClass.instances`, referenced by their name.

A UMLClass can be called as such:

> UMLClass.instances[CLASS-NAME]

## Constructor
### UMLClass(name, vars[], methods[])
The UMLClass constructor has one required parameter, `name`, and two optional parameters: `vars` and `methods`, which should be arrays. `vars` and `methods` are initialized as empty arrays by default.

## Other Methods

### UMLClass.add(name)
Creates a new class. Returns [name] if success, returns null if fail.

### UMLClass.addVar(className, varName) | UMLClass.addMethod(className, methodName)
Given the name of an existing UMLClass and the name for a new variable/method, pushes varName/methodName to the end of that UMLClass's vars or methods array. No return value currently.

### UMLClass.deleteVar(className, varName) | UMLClass.deleteMethod(className, methodName)
Given the name of an existing UMLClass and the name of an existing variable/method, removes varName/methodName from that UMLClass's vars or methods array. No return value currently.

### UMLClass.convertRec2Obj(classRow)
convertRec2Obj stands for "convert record to object".
Given a JSON representation of a UMLClass, instantiates a UMLClass using the constructor. This is useful in recalling data from (text-only) local storage as well as loading external files.

### UMLClass.retrieveAll()
pulls the text string from localstorage["storage"] if it exists, then converts JSON to UMLClass objects and inserts them into UMLClass.instances