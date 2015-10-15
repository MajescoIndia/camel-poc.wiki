### Running Wildfly from maven :

we can use : [wildfly-maven-plugin-1.0.2.Final](http://docs.jboss.org/wildfly/plugins/maven/1.0.2.Final/)

**The Bad News :**



            <plugin>
				<groupId>org.wildfly.plugins</groupId>
				<artifactId>wildfly-maven-plugin</artifactId>
				<version>1.0.2.Final</version>
				<configuration>
					<jbossHome>D:\softwares\wildfly-8.2.0.Final</jbossHome>
					<filename>${project.build.finalName}.war</filename>
				</configuration>
			</plugin> 

This supposed to run WildFly and deploy the  war file on `mvn wildfly:run` command. but unfortunately there are some issue while accessing the context and not working as expected.

**The Good news :** 

we can use `mvn wildfly:redeploy` to deploy currently built war file to an already running WildFly instance with some modification in configuration. (at least the hideous task of doing `mvn clean install` and copying war file can be eliminated)





            <plugin>
				<groupId>org.wildfly.plugins</groupId>
				<artifactId>wildfly-maven-plugin</artifactId>
				<version>1.0.2.Final</version>
				<configuration>
					<hostname></hostname>
					<address>172.16.84.62</address>
					<port>9991</port>
				</configuration>
			</plugin>

here we need to mention WildFly management port number.