# 服务调用方式

服务与服务之间通讯基于http restful。

* ribbon + restTemplate
* feign

### ribbon

一个负载均衡客户端，控制http和tcp的一些行为。

	@SpringBootApplication
	@EnableDiscoveryClient
	public class ServiceRibbonApplication {
	
	    public static void main(String[] args) {
	        SpringApplication.run(ServiceRibbonApplication.class, args);
	    }
	
	    @Bean
	    @LoadBalanced
	    RestTemplate restTemplate() {
	        return new RestTemplate();
	    }
	
	}

`@EnableDiscoveryClient` 注册到服务注册中心

ioc注入一个`RestTemplate`的bean

`@LoadBalance` 声明开启负载均衡


	@Service
	public class HelloService {
	
	    @Autowired
	    RestTemplate restTemplate;
	
	    public String hiService(String name) {
	        return restTemplate.getForObject("http://SERVICE-HI/hi?name="+name,String.class);
	    }
	
	}

创建一个调用外部服务的service

	@RestController
	public class HelloControler {
	
	    @Autowired
	    HelloService helloService;
	
	    @RequestMapping(value = "/hi")
	    public String hi(@RequestParam String name){
	        return helloService.hiService(name);
	    }
	}

在当前服务的控制器中调用外部服务


### 当前架构

![](https://sidfate.oss-cn-hangzhou.aliyuncs.com/2279594-9f10b702188a129d.png)