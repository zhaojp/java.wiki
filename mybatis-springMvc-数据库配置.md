http://haohaoxuexi.iteye.com/blog/1843309  

主要是 sqlSessionFactory 这个重要的bean的配置  还有dataSource这个bean的配置
   <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">    
              <property name="dataSource" ref="dataSource" />  
              <property name="typeAliasesPackage" value="com.yeahmobi.ymboost.dal" />  
   </bean>  

     <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">  
              <property name="driverClassName" value="@jdbc.driverClassName@" />  
              <property name="url" value="@jdbc.url@" />  
              <property name="username" value="@jdbc.username@" />  
              <property name="password" value="@jdbc.password@" />  
              <!-- Á¬½Ó³ØÖÐ¿ÉÍ¬Ê±Á¬½Ó×î´óÁ¬½ÓÊý -->  
              <property name="maxActive" value="50" />
              <property name="initialSize" value="1" />
              <!-- »ñÈ¡Á¬½ÓÅ×³öÒì³£Ç°×î³¤µÈ´ýÊ±¼ä -->
              <property name="maxWait" value="60000" />
              <!-- Á¬½Ó³ØÖÐ×î´óºÍ×îÐ¡¿ÕÏÐÊý -->
              <property name="maxIdle" value="15" />
              <property name="minIdle" value="5" />
              <!-- sleep millisecond of idle connection eviction thread  -->
              <property name="timeBetweenEvictionRunsMillis" value="600000"/>
              <!-- minimum millisecond of idle connection-->
              <property name="minEvictableIdleTimeMillis" value="3600000"/>
       </bean>
