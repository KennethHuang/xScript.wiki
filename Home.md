Welcome to the xScript wiki!

xScript, xml script, has <if>, <for>, <while> tag, allow you to simplify your repeating work. You can just use XML, not Programming language.

_Now, xScript only has base logical tag, other tag is working in progress, like database, io, user interface, etc_

Example:
`<?xml version="1.0"?>`

`<script xmlns="xScript">`

	`<method name="main">`
		`<call name="listArray" ref="{[1,2,3,5,7,11]}"/>`
	`</method>`
	`<method name="listArray" param="ref">`
		`<for ref="{$ref}">`
			`<println value="{$@ref}"/>`
		`</for>`
	`</method>`
`</script>`

The output:
`1`
`2`
`3`
`5`
`7`
`11`


***

## <script>

Every xScript doc should start with <script> tag.