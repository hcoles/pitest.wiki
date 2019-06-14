Hi,
My project has multiple modules. I'm using PITest 1.4.0 version with classpath 'info.solidsoft.gradle.pitest:gradle-pitest-plugin:1.4.0'
I have pit stage after build and unit test in Jenkins. But when comes to PIT stage, it is taking long time and exited with memory error. My build slaves have enough memory and Is there anything Do I need to add?
Please help me on this issue.
My code is 
1. `pitest {`
1.             `failWhenNoMutations = false`
1.             `outputFormats = ['XML', 'HTML']`
1.             `pitestVersion = "1.4"`
1.             `targetClasses = ['.']`
1.             `jvmArgs = ['-Xmx2048m', '-Xms1024m']`
1.             `threads = 4`
1.             `dependencyDistance = 1`
1.             `useClasspathFile = true         //useful with bigger projects on Windows `
1.             `enableDefaultIncrementalAnalysis = true`
1.             `timestampedReports = false`
1.             `timeoutConstInMillis = 30000`
1.             `mutators = [`
1.                     `"CONDITIONALS_BOUNDARY",`
1.                     `"NEGATE_CONDITIONALS",`
1.                     `"REMOVE_CONDITIONALS",`
1.                     `"MATH",`
1.                     `"INCREMENTS",`
1.                     `"INVERT_NEGS",`
1.                     `"INLINE_CONSTS",`
1.                     `"RETURN_VALS",`
1.                     `"VOID_METHOD_CALLS",`
1.                     `"TRUE_RETURNS",`
1.                     `"FALSE_RETURNS",`
1.                     `"PRIMITIVE_RETURNS",`
1.                     `"EMPTY_RETURNS",`
1.                     `"NULL_RETURNS",`
1.                     `"NON_VOID_METHOD_CALLS",`
1.                     `"CONSTRUCTOR_CALLS",`
1.                     `"EXPERIMENTAL_SWITCH"`
1.                     `]`
1.         `}`
1.     `}`
