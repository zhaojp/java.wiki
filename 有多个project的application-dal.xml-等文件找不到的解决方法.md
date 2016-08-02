这些配置文件首先要放在以下目录下：  
src/main/resources/application-dal.xml  

其次在project-webapp下的build.gradle 中一定要包含以下依赖，这样才会把多个目录都编译上，不然怎么也找不到文件  
dependencies{  
    compile project(':first-core'),project(':first-dal')  
}  

我就是因为没有在webapp中的build.gradle中配置dependencies所以浪费了太多的时间。  

dependencies 配置完之后最后再执行下 gradle idea 来重新生成下ide的一些信息，这样就可以得到正确的代码补全提示。  



 

