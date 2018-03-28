
# 服务调用方式

服务与服务之间通讯基于http restful。

* ribbon + restTemplate
* feign

### feign

@EnableFeignClients

	@FeignClient(value = "service-hi")
	public interface SchedualServiceHi {

	    @RequestMapping(value = "/hi",method = RequestMethod.GET)
	    String sayHiFromClientOne(@RequestParam(value = "name") String name);
	}

定义一个 feign 接口

@FeignClient 指定调用的服务名称

	@RestController
	public class HiController {
	
	    @Autowired
	    SchedualServiceHi schedualServiceHi;
	    @RequestMapping(value = "/hi",method = RequestMethod.GET)
	    public String sayHi(@RequestParam String name){
	        return schedualServiceHi.sayHiFromClientOne(name);
	    }
	}

在控制器中使用 `feign client` 的服务