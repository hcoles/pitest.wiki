Hi,
My project has multiple modules. I'm using PITest 1.4.0 version with classpath 'info.solidsoft.gradle.pitest:gradle-pitest-plugin:1.4.0'
I have pit stage after build and unit test in Jenkins. But when comes to PIT stage, it is taking long time and exited with memory error. My build slaves have enough memory and Is there anything Do I need to add?
Please help me on this issue.
My code is 
`pitest {`
            `failWhenNoMutations = false`
            `outputFormats = ['XML', 'HTML']`
            `pitestVersion = "1.4"`
            `targetClasses = ['.']`
            `jvmArgs = ['-Xmx2048m', '-Xms1024m']`
            `threads = 4`
            `dependencyDistance = 1`
            `useClasspathFile = true         //useful with bigger projects on Windows `
            `enableDefaultIncrementalAnalysis = true`
            `timestampedReports = false`
            `timeoutConstInMillis = 30000`
            `mutators = [`
                    `"CONDITIONALS_BOUNDARY",`
                    `"NEGATE_CONDITIONALS",`
                    `"REMOVE_CONDITIONALS",`
                    `"MATH",`
                    `"INCREMENTS",`
                    `"INVERT_NEGS",`
                    `"INLINE_CONSTS",`
                    `"RETURN_VALS",`
                    `"VOID_METHOD_CALLS",`
                    `"TRUE_RETURNS",`
                    `"FALSE_RETURNS",`
                    `"PRIMITIVE_RETURNS",`
                    `"EMPTY_RETURNS",`
                    `"NULL_RETURNS",`
                    `"NON_VOID_METHOD_CALLS",`
                    `"CONSTRUCTOR_CALLS",`
                    `"EXPERIMENTAL_SWITCH"`
                    `]`
        `}`
    `}`
