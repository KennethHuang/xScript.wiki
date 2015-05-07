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
_kenh.xscript.annotation._
_kenh.xscript.annotation._
_kenh.xscript.annotation._
_kenh.xscript.annotation._
_kenh.xscript.annotation._
_kenh.xscript.annotation._



