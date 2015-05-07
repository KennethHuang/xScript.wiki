# Class

The easy way to define your own element is use:  
1) _kenh.xscript.impl.BaseElement_,   
2) or _kenh.xscript.impl.NormalElement_ ( do not allow text, do not allow &lt;script&gt;, &lt;method&gt;, &lt;include&gt; as sub-element. )   
3) or _kenh.xscript.impl.NoChildElement_ ( do not allow text and sub-elements. )

***

# Processing method

The method name with _process_ or _@kenh.xscript.annotation.Processing_ is processing method.  

Processing method is used to define what this element can do.

If processing method need some attribute, just use _@kenh.xscript.annotation.Attribute_.  

Example:  
	
	/*
	 * When xml element with attribute "one" and "two", this method will be invoked.
	 */
	public void process(@Attribute("one") String s1, @Attribute("two") String s2) {
		... 
	}

	/*
	 * When xml element only with attribute "one", this method will be invoked.
	 */
	public void process(@Attribute("one") String s1) {
		... 
	}


***

# Annotation

_kenh.xscript.annotation.Attribute_ -- specify the attribute of element.  

_kenh.xscript.annotation.IgnoreSuperClass_ -- ignore super class's all processing method.  

_kenh.xscript.annotation.Exclude_ -- List all illegal sub elements.  

_kenh.xscript.annotation.Include_ -- List all legal sub elements and the amount.  

_kenh.xscript.annotation.Primal_ -- the attribute's value will not be parsed by Parser. For example, "{1+1}", without this annotation, the attribute value is "2"; with this annotation, the value is "{1+1}".  

_kenh.xscript.annotation.Processing_ -- specify the processing method.  

_kenh.xscript.annotation.Reparse_ -- the value of attribute will be parsed again. For example, "{1+1}+1", with this annotation, it just like "{{1+1}+1}", then attribute value is "3", not "2+1".  

_kenh.xscript.annotation.Text_ -- specify whether this element is support text or nor.

***

# Load your own element

1) The easy way is use _xmlns_ attribute of xml doc.  

	<?xml version="1.0"?>
	<script name="example" xmlns:yours="your.xscript.package" xmlns:f.yours="your.expl.package"> 
		<method name="main">  
			<yours:yourelement attribute="{#yours:yourfunction()}"/>
		</method>  
	</script>

2) use _kenh.xscript.Environment.setElementPackage(String, String)_ method   
3) use _kenh.xscript.Extension_. (It use class _java.util.ServiceLoader_ to load. Please see _java.util.ServiceLoader_ for more detail)





