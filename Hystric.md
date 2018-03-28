
# 断路器

在微服务架构中，根据业务来拆分成一个个的服务，服务与服务之间可以相互调用（RPC），在 `Spring Cloud` 可以用 `RestTemplate+Ribbon` 和 `Feign` 来调用。为了保证其高可用，单个服务通常会集群部署。由于网络原因或者自身的原因，服务并不能保证100%可用，如果单个服务出现问题，调用这个服务就会出现线程阻塞，此时若有大量的请求涌入，Servlet容器的线程资源会被消耗完毕，导致服务瘫痪。服务与服务之间的依赖性，故障会传播，会对整个微服务系统造成灾难性的严重后果，这就是服务故障的“雪崩”效应。

当对特定的服务的调用的不可用达到一个阀值（Hystric 是5秒20次） 断路器将会被打开。

断路打开后，为避免连锁故障，通过fallback方法可以直接返回一个固定值。

### Ribbon

在ribbon中使用hystric

@EnableHystrix

	@Service
	public class HelloService {
	
	    @Autowired
	    RestTemplate restTemplate;
	
	    @HystrixCommand(fallbackMethod = "hiError")
	    public String hiService(String name) {
	        return restTemplate.getForObject("http://SERVICE-HI/hi?name=" + name, String.class);
	    }
	
	    public String hiError(String name) {
	        return "hi,"+name+",sorry for error!";
	    }
	}

@HystrixCommand 指定fallback方法

### Feign

在 feign 中使用 hystric

feign 自带断路器，需要在配置文件中启用

`feign.hystrix.enabled = true`


	@FeignClient(value = "service-hi", fallback = SchedualServiceHiHystric.class)
	public interface SchedualServiceHi {
	
	    @RequestMapping(value = "/hi",method = RequestMethod.GET)
	    String sayHiFromClientOne(@RequestParam(value = "name") String name);
	}

@FeignClient 中的 fallback 指定类，SchedualServiceHiHystric类需要实现 SchedualServiceHi

	@Component
	public class SchedualServiceHiHystric implements SchedualServiceHi {
	    @Override
	    public String sayHiFromClientOne(String name) {
	        return "sorry " + name;
	    }
	}

### dashboard

hystrix 还可以提供web形式的仪表盘，查看接口的监控流

@EnableHystrixDashboard