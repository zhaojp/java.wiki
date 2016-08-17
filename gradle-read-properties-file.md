Properties props = new Properties()   
props.load(new FileInputStream("yourPath/credentials.properties"))   
project.setProperty('props', props)  