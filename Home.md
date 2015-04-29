Welcome to the ExpL wiki!

_* Now, xScript only has base logical tag, other tag is working in progress, like database, io, user interface, etc_


xScript, xml script, has &lt;if&gt;, &lt;for&gt;, &lt;while&gt; tag, allow you to simplify your repeating work. You can just use xml, not Programming language. 

Example:

	<?xml version="1.0"?>
	<script xmlns="xScript"> 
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

## &lt;script&gt;

Every xScript doc should start with &lt;script&gt; tag.