Properties props = new Properties()   
props.load(new FileInputStream("yourPath/credentials.properties"))   
project.setProperty('props', props)  

    processResources {  
        from(sourceSets.main.resources.srcDirs) {  
            filter(org.apache.tools.ant.filters.ReplaceTokens,   
                    tokens: rootProject['props']  
            )  
        }  
    }  