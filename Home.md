Welcome to the ExpL wiki!

**_* Now, xScript only has base logical tag, other tags are working in progress, like database, io, user interface, etc_**

**xScript use [ExpL](https://github.com/KennethHuang/ExpL) to parse expressions.  
To avoid class verion conflict, I use JBoss Modules. All .jar files that xScript reply on, is in _modules_ folder.   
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
***

# &lt;script&gt;

Every xScript doc should start with &lt;script&gt; tag. 

### Attribute

_name_ -- The name of this script, this name will store to variable _@xScript_, you can use {@xScript} to get the value of this attribute.
_main-method_ -- xScript will find the method with this name to invoke. The default vaue is _main_, so if this tag do not have this attribute, the method with the name _'main'_ will be invoked.

### Sub-elements

&lt;set&gt;, &lt;method&gt;, &lt;include&gt;

### Example
	<?xml version="1.0"?>
	<script name="example" main-method="main"> 
		<method name="main">  
		</method>  
	</script>

***

# &lt;set&gt;

