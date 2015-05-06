Welcome to the ExpL wiki!

**_* Now, xScript only has base logical tag, other tags are working in progress, like database, io, user interface, etc_**

**xScript use [ExpL](https://github.com/KennethHuang/ExpL) to parse expressions.  
To avoid class verion conflict, I use JBoss Modules. All jar files that xScript reply on, is in _modules_ folder.   
The _bin_ folder has bat file to start xScript through JBoss Modules.**  


xScript, xml script, has &lt;if&gt;, &lt;for&gt;, &lt;while&gt; tag, allow you to simplify your repeating work. You can just use xml, not Programming language. 

Example:

	<?xml version="1.0"?>
	<script> 
		<method name="main">  
			<call name="listArray" ref="{[1,2,3,5,7,11]}"/> 
		</method>  
		<method name="listArray" param="ref">
			<for ref="{$ref}">
				<println value="{$@ref}"/>
			</for>
		</method>	
	</script>


The output:

	1
	2
	3
	5
	7
	11



***
***

# &lt;script&gt;

Every xScript doc should start with &lt;script&gt; tag. 

### Attribute

_name_ -- the name of this script, this name will store to variable _@xScript_, you can use {@xScript} to get the value of this attribute.

_main-method_ -- xScript will find the method with this name to invoke. The default vaue is _main_, so if this tag do not have this attribute, the method with the name _'main'_ will be invoked.

### Sub-elements

&lt;set&gt;, &lt;method&gt;, &lt;include&gt;

### Variable

@xScript -- the name of script.

@home -- if you use xml file, the value is the path of the folder that the file place, otherwise, the value is use's directory.

### Example
	<?xml version="1.0"?>
	<script name="example" main-method="main"> 
		<method name="main">  
			<println>Name: {@xScript}</println>
			<println>Home: {@home}</println>
		</method>  
	</script>

***

# &lt;set&gt;

Initial a variable with specify value.

### Attribute

_var_ -- the name of variable.

_value_ -- the value.

_default_ -- the default value when attribute _value_ is empty.

### Sub-elements

&lt;condition&gt;

### Modifier

_set_ support two modifiers: _public_, _final_. 

_public_ means this variable is publics, it can be used anywhere. The &lt;set&gt; under &lt;script&gt; is publics automatically.

_final_ means this variable can't be changed anymore.

### Example

	<set var="result" value="1">
		<condition cond="{result}==0" value="2"/>
		<condition cond="{result}==1" value="3"/>
		<condition cond="{result}==2" value="4"/>
	</set>
	<set var="public final my_var" value="1" />

***

# &lt;condition&gt;

Sub-element of _Set_, the condition check for _Set_.

### Attribute

cond -- the condition.

value -- the value.

***

# &lt;method&gt;

A method tag.

### Attribute

name -- the name of method.

param -- the parameters.

### Sub-elements

All except for &lt;method&gt;, &lt;script&gt;, &lt;include&gt;

### Modifier

the _param_ suport 3 modifiers: _final_, _required_, _default_.

_final_ means this parameter can't be changed anymore.

_required_ means this parameter is required, when this method is called.

_default_ means default value when this parameter is blank.

### Example
	<method name="method1" param="required var1, final required var2, final var3, default({'abc'}) var4">
		...
	</method>

***

# &lt;call&gt;

invoke the method.

### Attribute

name -- the name of method.

var -- the variable store the value of method's return value.

other attribute, the parameter of method.

***
***

# The scope of variable

# The namespace of xScript doc
