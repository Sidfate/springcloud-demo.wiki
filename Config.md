
# 配置中心

在分布式系统中，由于服务数量巨多，为了方便服务配置文件统一管理，实时更新，所以需要分布式配置中心组件。在Spring Cloud中，有分布式配置中心组件spring cloud config ，它支持配置服务放在配置服务的内存中（即本地），也支持放在远程Git仓库中。在spring cloud config 组件中，分两个角色，一是config server，二是config client。


### Config Server

一般将配置文件存放在git仓库里

@EnableConfigServer

	spring.application.name=config-server
	server.port=8888
	
	spring.cloud.config.server.git.uri=https://github.com/Sidfate/springcloud-demo
	spring.cloud.config.server.git.searchPaths=respo
	spring.cloud.config.label=master
	spring.cloud.config.server.git.username=
	spring.cloud.config.server.git.password=

* spring.cloud.config.server.git.uri：配置git仓库地址
* spring.cloud.config.server.git.searchPaths：配置仓库路径
* spring.cloud.config.label：配置仓库的分支
* spring.cloud.config.server.git.username：访问git仓库的用户名
* spring.cloud.config.server.git.password：访问git仓库的用户密码

该项目中使用了当前github仓库中respo中的config-client-dev.properties

> foo = foo version 3

启动程序，访问 `http://localhost:8888/foo/dev`，返回：

	{
		"name": "foo",
		"profiles": ["dev"],
		"label": "master",
		"version": "792ffc77c03f4b138d28e89b576900ac5e01a44b",
		"state": null,
		"propertySources": []
	}

http请求地址和资源文件映射如下:

* /{application}/{profile}[/{label}]
* /{application}-{profile}.yml
* /{label}/{application}-{profile}.yml
* /{application}-{profile}.properties
* /{label}/{application}-{profile}.properties

### Config Client

	spring.application.name=config-client
	spring.cloud.config.label=master
	spring.cloud.config.profile=dev
	spring.cloud.config.uri= http://localhost:8888/
	server.port=8881

spring.cloud.config.profile 配置的环境
spring.cloud.config.uri 配置中心的地址

	@SpringBootApplication
	@RestController
	public class ConfigClientApplication {
	
	    public static void main(String[] args) {
	        SpringApplication.run(ConfigClientApplication.class, args);
	    }
	
	    @Value("${foo}")
	    String foo;
	    @RequestMapping(value = "/hi")
	    public String hi(){
	        return foo;
	    }
	}

提供一个hi接口获取foo的配置

> foo version 2


config-client从config-server获取了foo的属性，而config-server是从git仓库读取的

### Service Config

当服务实例很多时，都从配置中心读取文件，这时可以考虑将配置中心做成一个微服务，将其集群化，从而达到高可用。

修改config server和config client，像之前一样注册到服务注册中心，注意在config client中添加以下配置

	spring.cloud.config.discovery.enabled=true
	spring.cloud.config.discovery.serviceId=config-server

* spring.cloud.config.discovery.enabled 是从配置中心读取文件。
* spring.cloud.config.discovery.serviceId 配置中心的servieId，即服务名。

在读取配置文件不再写ip地址，而是服务名，这时如果配置服务部署多份，通过负载均衡，从而高可用。