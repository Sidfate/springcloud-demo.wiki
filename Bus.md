
# 消息总线

Spring Cloud Bus 将分布式的节点用轻量的消息代理连接起来。它可以用于广播配置文件的更改或者服务之间的通讯，也可以用于监控。本文要讲述的是用Spring Cloud Bus实现通知微服务架构的配置文件的更改，使用了rabbitmq作为消息系统。

### Config Client

添加配置

	spring.rabbitmq.host=localhost
	spring.rabbitmq.port=5672
	# spring.rabbitmq.username=
	# spring.rabbitmq.password=

依次启动eureka-server、confg-cserver,启动两个config-client，端口为：8881、8882。

访问http://localhost:8881/hi 或者http://localhost:8882/hi 浏览器显示：

> foo version 2

修改github的repos中的foo配置值：`foo version 3`，现在我们不需要重启，只需要发送post请求：[http://localhost:8881/bus/refresh](http://localhost:8881/bus/refresh)，你会发现config-client会重新读取配置文件

这时我们再访问http://localhost:8881/hi 或者http://localhost:8882/hi 浏览器显示：

> foo version 3

对8881发起的post请求会发送一个消息，由消息总线向其他的服务传递，从而是整个微服务集群都更新的配置的值，所以你能看到8882的配置也改变了。


/bus/refresh接口可以指定服务，即使用”destination”参数，比如 “/bus/refresh?destination=customers:**” 即刷新服务名为customers的所有服务，不管ip。

