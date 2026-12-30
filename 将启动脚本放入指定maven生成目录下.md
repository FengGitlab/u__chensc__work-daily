maven package引入启动脚本

需求

1. 使用maven package打包命令，将启动脚本放入`target/script`中

实现

1. 配置pom文件的build

   ```xml
       <build>
           <plugins>
               <plugin>
                   <groupId>org.springframework.boot</groupId>
                   <artifactId>spring-boot-maven-plugin</artifactId>
                   <version>${spring-boot.version}</version>
               </plugin>
           </plugins>
           <resources>
   <!--            将script脚本放入到target/script中-->
               <resource>
                   <directory>../script</directory>
                   <includes>
                       <include>**/*.sh</include>
                   </includes>
                   <targetPath>${project.build.directory}/script/</targetPath>
               </resource>
           </resources>
       </build>
   ```

原理

使用maven的参数配置`${${project.build.directory}}`默认为`target`目录，再指定`<targetPath>`即可

使用`resource`将对应的脚本路径包含进来

结果

![image-20220426153750342](将启动脚本放入指定maven生成目录下.assets/image-20220426153750342.png)