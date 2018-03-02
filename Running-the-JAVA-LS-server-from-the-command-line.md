#### Running the JAVA LS server

1. Choose a connection type from "Managing connection types" section below, and then set those environment variables in your terminal prior to continuing

2. Make sure to build the server using the steps above in the "Building from command line" section

3. `cd` into the build directory of the project: `/org.eclipse.jdt.ls.product/target/repository`

4. Prior to starting the server, make sure that your socket (TCP or sock file) server is running for both the IN and OUT sockets. You will get an error if the JDT server cannot connect on your ports/files specified in the environment variables

5. To start the server in the active terminal, run:
```bash
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=1044 -Declipse.application=org.eclipse.jdt.ls.core.id1 -Dosgi.bundles.defaultStartLevel=4 -Declipse.product=org.eclipse.jdt.ls.core.product -Dlog.protocol=true -Dlog.level=ALL -noverify -Xmx1G -jar ./plugins/org.eclipse.equinox.launcher_1.4.0.v20161219-1356.jar -configuration ./config_linux -data /path/to/data
```
When running with JDK9, you need to start the server with some extra parameters:
```
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=1044 -Declipse.application=org.eclipse.jdt.ls.core.id1 -Dosgi.bundles.defaultStartLevel=4 -Declipse.product=org.eclipse.jdt.ls.core.product -Dlog.protocol=true -Dlog.level=ALL -noverify -Xmx1G -jar ./plugins/org.eclipse.equinox.launcher_1.4.0.v20161219-1356.jar -configuration ./config_linux -data /path/to/data --add-modules=ALL-SYSTEM --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/java.lang=ALL-UNNAMED
```

6. Choosing a value for `-configuration`: this is the path to your platform's configuration directory. For linux, use `./config_linux`. For windows, use `./config_win`. For mac/OS X, use `./config_mac`.

7. Choosing a value for `-data`: the value for your data directory, should be the directory where your active workspace is, and you wish for the java langserver to add in its default files. Should also be the absolute path to this directory, ie., /home/username/workspace

8. Notes about debugging: the `-agentlib:` is for connecting a java debugger agent to the process, and if you wish to debug the server from the start of execution, set `suspend=y` so that the JVM will wait for your debugger prior to starting the server

9. Notes on jar versions: the full name of the build jar file above, `org.eclipse.equinox.launcher_1.4.0.v20161219-1356.jar`, may change incrementally as the project version changes. If java complains about jar not found, then look for the latest version of the `org.eclipse.equinox.launcher_*` jar in the `/org.eclipse.jdt.ls.product/target/repository/plugins` directory and replace it in the command after the `-jar`


### Managing connection types

The Java Language server supports sockets and standard streams of the server process
to communicate with the client. Client can communicate its preferred connection methods 
by setting up environment variables.

* To use a **plain socket**, set the following environment variables before starting the server:
   * `CLIENT_PORT`: the port of the socket to connect to
   * `CLIENT_HOST`: the host name to connect to. If not set, defaults to `localhost`.
   
   The connection will be used for in and output.
   
* To use standard streams(stdin, stdout) of the server process do not set any 
of the above environment variables and the server will fall back to standard streams. 

For socket, the client is expected to create the connections and wait for the server to connect.

#### Initialize Request

The [initialize](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#initialize) request recognizes the following options:

```typescript
interface InitializationOptions {
        /**
         * a list of Java LS extensions
         */
        bundles?: string[];
        /**
         * a list of workspace folders
         */
        workspaceFolders?: WorkspaceFolder[];
        /**
         * Java LS configuration settings
         */
        settings?: JavaConfigurationSettings[];
}
```

```typescript
interface JavaConfigurationSettings {
        /**
         * Java Configuration
         */
        java?: JavaConfiguration;

}
```

```typescript
interface JavaConfiguration {
        /**
         * Specifies the folder path to the JDK (8 or more recent) used to launch the Java Language Server.
         * On Windows, backslashes must be escaped, i.e."java.home":"C:\\Program Files\\Java\\jdk1.8.0_161"
         */
        home?: string;
        jdt?: JdtOptions;
        errors?: ErrorsOptions;
        configuration?: ConfigurationOptions;
        trace?: TraceOptions;
        import?: ImportOptions;
        /**
         * Enable/disable the references code lens,
         * default is false
         */
        referenceCodeLens?: EnabledOption;
        /**
         * Enable/disable the signature help,
         * default is false
         */
        signatureHelp?: EnabledOption;
        /**
         * Enable/disable the implementations code lens,
         * default is false
         */
        implementationsCodeLens?: EnabledOption;
        /**
         * Enable/disable default Java formatter,
         * default is true
         */
        format?: EnabledOption;
        saveActions? SaveActions;
        contentProvider? ContentProvider;
        /**
         * Enable/disable the 'auto build',
         * default is true
         */
        autobuild?: EnabledOption;
        completion: CompletionOptions;
}
```

```typescript
interface JdtOptions {
        ls: JdtLsOptions;
}
```

```typescript
interface JdtLsOptions {
        /**
         * Specifies extra VM arguments used to launch the Java Language Server.
         * Eg. use `-noverify -Xmx1G  -XX:+UseG1GC -XX:+UseStringDeduplication` to bypass class verification, 
         * increase the heap size to 1GB and enable String deduplication with the G1 Garbage collector,
         * default is "-noverify -Xmx1G -XX:+UseG1GC -XX:+UseStringDeduplication"
         */
        vmargs: string;
}
```

```typescript
interface EnabledOption {
        enabled: boolean;
}
```

```typescript
interface ErrorsOptions {
        incompleteClasspath: IncompleteClasspath;
}
```

```typescript
interface IncompleteClasspath {
        /**
         * Specifies the severity of the message when the classpath is incomplete for a Java file,
         * default is 'warning'
         */
        severity: SeverityKind;
}
```

```typescript
enum SeverityKind {
        ignore = 'ignore';
        info = 'info';
        warning = 'warning';
        error = 'error';
}
```

```typescript
interface ConfigurationOptions {
        /**
         * Specifies how modifications on build files update the Java classpath/configuration
         * default is 'interactive'
         */
        updateBuildConfiguration: UpdateBuildConfigurationKind;
        maven?: MavenOptions;
}
```

```typescript
enum UpdateBuildConfigurationKind {
        disabled = 'disabled';
        interactive = 'interactive';
        automatic = 'automatic';
}
```

```typescript
interface TraceOptions {
        /**
         * Traces the communication between VS Code and the Java language server,
         * default is 'of'
         */
        server: TraceKind;
}
```

```typescript
enum TraceKind {
        off = 'off';
        messages = 'messages';
        verbose = 'verbose';
}
```

```typescript
interface ImportOptions {
        /**
         * Enable/disable the Gradle importer,
         * default is true
         */
        gradle: EnabledOption;
        /**
         * Enable/disable the Maven importer,
         * default is true
         */
        maven: EnabledOption;
        /**
         * Configure glob patterns for excluding folders,
         * default is 
         * [
         *   "**/node_modules/**",
         *   "**/.metadata/**",
         *   "**/archetype-resources/**",
         *   "**/META-INF/maven/**"
         * ]
         */
        exclusions: string[];
}
```

```typescript
interface MavenOptions {
        /**
         * Absolute path to Maven's settings.xml"
         */
        userSettings: string;

}
```

```typescript
interface SaveActions {
        /**
         * Enable/disable auto organize imports on save action,
         * default is false
         */
        organizeImports: boolean;

}
```

```typescript
interface ContentProvider {
        /**
         * Preferred content provider (a 3rd party decompiler id, usually)
         */
        preferred: string;

}
```

```typescript
interface CompletionOptions {
        /**
         * Defines a list of static members or types with static members.
         * Content assist will propose those static members even if the import is missing
         * default is
         * [
         *   "org.junit.Assert.*",
         *   "org.junit.Assume.*",
         *   "org.junit.jupiter.api.Assertions.*",
         *   "org.junit.jupiter.api.Assumptions.*",
         *   "org.junit.jupiter.api.DynamicContainer.*",
         *   "org.junit.jupiter.api.DynamicTest.*"
         * ]
         */
        favoriteStaticMembers?: string[];
        /** 
         * Defines the sorting order of import statements. 
         * A package or type name prefix (e.g. 'org.eclipse') is a valid entry.
         * An import is always added to the most specific group.
         * default is
         * [
         *   "java",
         *   "javax",
         *   "com",
         *   "org"
         * ]
        importOrder?: string;

}
```

**Example:**

```json
InitializeParams: {
    ...
    "initializationOptions": {
        "bundles": [
        ],
        "workspaceFolders": [
            "file:///home/snjeza/Project"
        ],
        "settings": {
            "java": {
                "home": "/usr/local/jdk-9.0.1",
                "jdt": {
                    "ls": {
                        "vmargs": "-noverify -Xmx1G -XX:+UseG1GC -XX:+UseStringDeduplication"
                    }
                },
                "errors": {
                    "incompleteClasspath": {
                        "severity": "warning"
                    }
                },
                "configuration": {
                    "updateBuildConfiguration": "interactive",
                    "maven": {
                        "userSettings": null
                    }
                },
                "trace": {
                    "server": "verbose"
                },
                "import": {
                    "gradle": {
                        "enabled": true
                    },
                    "maven": {
                        "enabled": true
                    },
                    "exclusions": [
                        "**/node_modules/**",
                        "**/.metadata/**",
                        "**/archetype-resources/**",
                        "**/META-INF/maven/**",
                        "/**/test/**"
                    ]
                },
                "referencesCodeLens": {
                    "enabled": false
                },
                "signatureHelp": {
                    "enabled": false
                },
                "implementationsCodeLens": {
                    "enabled": false
                },
                "format": {
                    "enabled": true
                },
                "saveActions": {
                    "organizeImports": false
                },
                "contentProvider": {
                    "preferred": null
                },
                "autobuild": {
                    "enabled": false
                },
                "completion": {
                    "favoriteStaticMembers": [
                        "org.junit.Assert.*",
                        "org.junit.Assume.*",
                        "org.junit.jupiter.api.Assertions.*",
                        "org.junit.jupiter.api.Assumptions.*",
                        "org.junit.jupiter.api.DynamicContainer.*",
                        "org.junit.jupiter.api.DynamicTest.*"
                    ],
                    "importOrder": [
                        "java",
                        "javax",
                        "com",
                        "org"
                    ]
                }
            }
        }
    },
    ...
}
```