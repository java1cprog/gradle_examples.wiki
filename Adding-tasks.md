`task first {`
	`doLast{ task -> println "Run ${task.name}" }`
`}`

`task second {`
	`doLast{ task -> println "Run ${task.name}" }`
`}`


`second.dependsOn = ['first']`

`task third(dependsOn: 'second'){`
	`doLast{ task -> println "Run ${task.name}"  }`
`}`